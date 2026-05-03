# AnomalyDiffusion Execution Plan

調査対象: `./anomalydiffusion/` (AAAI 2024, *AnomalyDiffusion: Few-Shot Anomaly Image Generation with Diffusion Model*)
作成日: 2026-05-02 / 最終更新: 2026-05-03
担当: ai.agent@tomomi-research.com
ホスト環境: Windows 11 / RTX 3060 Laptop (6 GB VRAM) / Driver 595.97 (CUDA 13.2)

> **状態**: path (a) → (b) の実行完了。
> - **path (a)** = Stage 3 (U-Net 評価, 15 カテゴリ) ✅
> - **path (b)** = 単一ペア `(capsule, crack)` の Stage 2-b/c 生成 ✅
> 実施したコード変更・追加インストールの一覧は §8 末尾と §11 を参照。

---

## 1. Repository Overview

### 1.1 トップレベル構成 (`anomalydiffusion/` 直下)

| パス | 役割 |
|---|---|
| `main.py` | **Stage 1**: アノマリ生成 LDM ファインチューニング (PyTorch-Lightning エントリ) |
| `train_mask.py` | **Stage 2-a**: マスク生成 LDM のファインチューニング (`main.py` のほぼ複製) |
| `generate_mask.py` | **Stage 2-b**: 学習済みマスク LDM から二値マスクをサンプリング |
| `generate_with_mask.py` | **Stage 2-c**: マスクを条件にして異常画像-マスクペアを生成 |
| `run-mvtec.py` | Stage 2 のオーケストレータ。MVTec-AD 全 73 (category, anomaly) を `os.system` でループ実行 |
| `train-localization.py` | **Stage 3-a**: DRAEM 系 U-Net を生成データで学習 |
| `test-localization.py` | **Stage 3-b**: U-Net による画像/ピクセル AUROC・AP・AU-PRO 評価 |
| `train-classification.py` | **Stage 4-a**: ResNet-34 による異常クラス分類器の学習 |
| `test-classification.py` | **Stage 4-b**: 分類器の評価 |
| `cal_ic_lpips.py` | 生成データの IC-LPIPS 多様性指標 |
| `name-anomaly.txt` | 73 個の MVTec-AD `category+anomaly_type` の正典リスト |
| `utils.py` | 学習データのオーグメンテーション (`random_transform` など) |
| `LICENSE`, `README.md`, `environment.yaml` | ライセンス・README・conda 環境定義 |

### 1.2 パッケージ構成

| パス | 役割 / 注意点 |
|---|---|
| `configs/latent-diffusion/` | LDM の YAML。**重要 2 本**: `txt2img-1p4B-finetune.yaml` (オリジナル Textual Inversion 用)、`txt2img-1p4B-finetune-encoder+embedding.yaml` (本論文の spatial encoder + multi-vector token 用) |
| `configs/autoencoder/` `configs/stable-diffusion/` | upstream LDM 由来の参考 YAML。本パイプラインでは未使用 |
| `ldm/` | Latent Diffusion 本体。`models/diffusion/ddpm.py` `ddim.py` `plms.py`、`modules/diffusionmodules/openaimodel.py` (UNet)、`modules/encoders/modules.py` (BERT 条件付け) |
| `ldm/modules/embedding_manager.py` | 元 Textual Inversion の EmbeddingManager (マスク LDM が利用) |
| `ldm/modules/embedding_manager2.py` | AnomalyDiffusion 拡張版 EmbeddingManager。spatial encoder + マルチベクトルトークン (アノマリ LDM 用) |
| `ldm/data/personalized.py` | MVTec-AD を読むデータセット群: `Personalized_mvtec_encoder` (Stage 1 学習)、`Personalized_mvtec_mask` (Stage 2-b)、`Positive_sample_with_generated_mask` (Stage 2-c) |
| `ldm/data/mask_generate.py` | パッチ風マスクの自動生成 (内部ユーティリティ) |
| `ldm/models/psp_encoder/` | spatial encoder の実体。**StyleGAN2 op (CUDA 拡張) を JIT コンパイルする** (`stylegan2/op/upfirdn2d.py` `fused_act.py`) |
| `ldm/my_model/op/` | 上と同様の StyleGAN2 風 CUDA 拡張 (本パイプラインでは未参照だが残骸として存在) |
| `taming/modules/autoencoder/lpips/` | taming-transformers から流用された LPIPS 損失 |
| `unet_utils/` | DRAEM 系 U-Net 一式。`model_unet.py` `data_loader.py` `loss.py` `au_pro_util.py` `tensorboard_visualizer.py` |
| `evaluation/clip_eval.py` | CLIP ベースのテキスト一致評価 (パイプライン本流ではオプション) |
| `scripts/` | upstream の txt2img / inpaint / ダウンロードスクリプト (本パイプラインでは未使用) |
| `models/ldm/text2img256/`, `models/first_stage_models/` | upstream LDM の **設定 YAML のみ**。実重みは別途ダウンロード必要 |

### 1.3 学習・推論・評価の入口の整理

- **学習エントリ**: `main.py` (Stage 1), `train_mask.py` (Stage 2-a), `train-localization.py` (Stage 3), `train-classification.py` (Stage 4)
- **推論/生成エントリ**: `generate_mask.py` (Stage 2-b), `generate_with_mask.py` (Stage 2-c)
- **評価エントリ**: `test-localization.py`, `test-classification.py`, `cal_ic_lpips.py`
- **設定ファイル**: `configs/latent-diffusion/txt2img-1p4B-finetune-encoder+embedding.yaml`, `configs/latent-diffusion/txt2img-1p4B-finetune.yaml`
- **データセット入口**: 全エントリが `--mvtec_path` または `--data_root` で **MVTec-AD のルート** を要求 (subfolder per category)

---

## 2. Entry Points

`run-mvtec.py:31` を見るとわかる通り、Stage 2 は **`os.system` でシェルコマンドを発行** する設計。Windows ではこれが最初の障害になる (詳細は §7)。

### 2.1 Stage 1 — アノマリ生成 LDM の学習 (`main.py`)

```
python main.py
  --spatial_encoder_embedding
  --data_enhance
  --base configs/latent-diffusion/txt2img-1p4B-finetune-encoder+embedding.yaml
  -t
  --actual_resume models/ldm/text2img-large/model.ckpt
  -n test
  --gpus 0,
  --init_word anomaly
  --mvtec_path=$path_to_mvtec_dataset
```
- 必須引数: `--mvtec_path` (`main.py:65`)
- ロード元 ckpt: `models/ldm/text2img-large/model.ckpt` (1.4B-param LDM, ommer-lab)
- 保存先: `logs/<run-name>/checkpoints/` (PL の `ModelCheckpoint`、2000 step 毎 / `txt2img-1p4B-finetune-encoder+embedding.yaml:108`)
- データセット: `ldm.data.personalized.Personalized_mvtec_encoder` が `<mvtec>/<category>/test/<anomaly>/` と `<mvtec>/<category>/ground_truth/<anomaly>/` を読む (`personalized.py:176-183`)
- バッチサイズ: 設定 YAML で 4 (`txt2img-1p4B-finetune-encoder+embedding.yaml:86`)

### 2.2 Stage 2 — マスク LDM 学習 + 画像-マスクペア生成 (`run-mvtec.py`)

```
python run-mvtec.py --data_path=$path_to_mvtec_dataset
# 必要に応じて --adaptive_mask (texture 系は付ける、structural 系は外す)
```
内部で次の 3 コマンドを 73 ループ全てに対して `os.system` で発行する:

1. `train_mask.py --mvtec_path=... --base configs/latent-diffusion/txt2img-1p4B-finetune.yaml -t --actual_resume ./models/ldm/text2img-large/model.ckpt -n test --gpus 0, --init_word crack --sample_name=<cat> --anomaly_name=<ano>` ⇒ `logs/mask-checkpoints/<cat>-<ano>/checkpoints/embeddings.pt`
2. `generate_mask.py --data_root=... --sample_name=<cat> --anomaly_name=<ano>` ⇒ `generated_mask/<cat>/<ano>/*.jpg` (cnt>500 で打ち切り)
3. `generate_with_mask.py --data_root=... --sample_name=<cat> --anomaly_name=<ano> [--adaptive_mask]` ⇒ `generated_dataset/<cat>/<ano>/{image,mask,image-mask,ori,recon}/` (cnt>500 で打ち切り)

> ⚠ `generate_mask.py:106` と `generate_with_mask.py:109-120` は **チェックポイントパスが完全ハードコード**: `logs/mask-checkpoints/<sample>-<anomaly>/checkpoints/embeddings.pt`、`logs/anomaly-checkpoints/checkpoints/{spatial_encoder.pt, embeddings.pt}`。CLI で上書きする手段はない。
> ⚠ `generate_mask.py` は `txt2img-1p4B-finetune.yaml` (オリジナル EmbeddingManager) を使い、`generate_with_mask.py` は `txt2img-1p4B-finetune-encoder+embedding.yaml` を使う。ここで EmbeddingManager を取り違えると壊れる。

### 2.3 Stage 3 — U-Net (異常検出 / 局在化)

```
python train-localization.py --generated_data_path=$gen --mvtec_path=$mvtec
python test-localization.py  --mvtec_path=$mvtec [--checkpoint_path=checkpoints/localization]
```
- 学習データ: `MVTec_Anomaly_Detection` (`unet_utils/data_loader.py`) が生成データ + MVTec の good 画像を混ぜる
- 評価データ: `MVTecDRAEMTestDataset_partial` が `<mvtec>/<cat>/test/` を読む
- ⚠ `train-localization.py:50` `test-localization.py:51` で **RGB→BGR 入れ替え** (`gray_batch[:,[2,1,0],:,:]`)。データローダ修正時は要保持。
- ⚠ README には `python test-localization.py --generated_data_path=$path_to_mvtec` とあるが、**実際の引数名は `--mvtec_path`** (test-localization.py:151)。README 表記が誤り。

### 2.4 Stage 4 — ResNet-34 分類

```
python train-classification.py --mvtec_path=$mvtec --generated_data_path=$gen
python test-classification.py  --mvtec_path=$mvtec --generated_data_path=$gen
```
- `torchvision.models.resnet34(pretrained=True)` を使用 (`train-classification.py:50`) — 初回はネット越しに pretrained 重みを取得しに行く
- `train-classification.py:60` で `num_workers=16` ハードコード (Windows では要 0 または 2 に下げる)

### 2.5 IC-LPIPS

```
python cal_ic_lpips.py --mvtec_path=$mvtec --gen_path=$gen
```
- `lpips` パッケージが必要 (environment.yaml に未記載)。`vgg` ネットの重みを HF から取りに行く。

---

## 3. Dependencies

`environment.yaml` に基づく。**全て古い**ことに注意。

### 3.1 conda チャネル (binary)

| 名前 | 指定 | コメント |
|---|---|---|
| python | 3.8.5 | EOL 寸前 (2024-10) |
| pip | 20.3 | |
| cudatoolkit | 11.3 | conda 配布 (実行時 CUDA。NVIDIA driver は 11.3+ をサポートしていれば動く) |
| pytorch | 1.12.1 | cu113 ビルド |
| torchvision | 0.13.1 | |
| numpy | 1.23.1 | |

### 3.2 pip 依存 (pinned)

| パッケージ | 指定 | 危険度 | 備考 |
|---|---|---|---|
| pytorch-lightning | 1.5.0 | **高** | `pytorch_lightning.utilities.distributed.rank_zero_only` という現在は別パスに移動した API を `main.py:18` で import |
| omegaconf | 2.1.1 | 中 | YAML パーサ。新版 (2.3+) と互換あるが古い API 依存箇所がある |
| transformers | 4.19.2 | **高** | `huggingface_hub` が暗黙依存。最近の `huggingface_hub` は API が変わっており、古い transformers を入れる場合は対応版を pin する必要がある |
| albumentations | 1.3.0 | 低 | |
| opencv-contrib-python | 4.3.0.36 | **高** | py3.8 / Windows 用 wheel が PyPI に**残っているか要確認**。動かなければ `opencv-contrib-python==4.5.5.64` 等にずらす必要 |
| imageio | 2.9.0 | 低 | |
| imageio-ffmpeg | 0.4.2 | 低 | |
| einops | 0.3.0 | 低 | |
| webdataset | 0.2.5 | 低 | パイプライン本流では未使用に見える |
| kornia | 0.6 | 中 | torch 1.12 と組み合わせ可 |
| open_clip_torch | 2.0.2 | 低 | |
| invisible-watermark | >=0.1.5 | 低 | |
| streamlit | 1.12.1 | 低 | パイプライン本流では未使用 |
| streamlit-drawable-canvas | 0.8.0 | 低 | |
| gradio | 3.16.2 | 低 | パイプライン本流では未使用 |
| torchmetrics | 0.6.0 | 中 | PL 1.5 と整合 |
| timm | 0.6.12 | 低 | |
| addict | 2.4.0 | 低 | |
| yapf | 0.32.0 | 低 | |
| prettytable | 3.6.0 | 低 | |
| safetensors | 0.2.7 | 低 | |
| basicsr | 1.4.2 | **高** | 最新 torchvision で `from torchvision.transforms.functional_tensor import rgb_to_grayscale` が削除されており import エラー (有名な不具合) |
| test-tube | >=0.7.5 | 低 | |
| (暗黙) lpips | — | 中 | `cal_ic_lpips.py:8` で必要 (`environment.yaml` 未記載) |
| (暗黙) sklearn | — | 中 | `train-localization.py:10` で必要 (`scikit-learn`) |
| (暗黙) tensorboard | — | 中 | `unet_utils/tensorboard_visualizer.py:3` で必要 |
| (暗黙) tqdm | — | 低 | |

### 3.3 ホスト環境との比較

| 項目 | プロジェクト想定 | 現環境 | 衝突リスク |
|---|---|---|---|
| OS | Ubuntu | Windows 11 | **高** (`os.system`, `num_workers=16`, JIT-CUDA) |
| Python | 3.8.5 | 不明 (グローバル: Microsoft Store stub) | 中 |
| CUDA driver | 11.8 想定 | 13.2 (driver 595.97) | 低 (新ドライバは 11.3 ランタイム互換) |
| GPU | 24 GB+ 想定 (V100/A100) | RTX 3060 Laptop **6 GB** | **致命的**: 1.4B-param LDM のフルファインチューニングは 6 GB ではほぼ不可能 |
| ビルド環境 | gcc 7.5 + nvcc | MSVC + CUDA Toolkit (未確認) | **高**: StyleGAN2 op の JIT 失敗の可能性 |

---

## 4. Required Assets

### 4.1 モデル重み

| 種類 | 配置先 | サイズ目安 | 入手元 |
|---|---|---|---|
| LDM ブートストラップ (1.4B txt2img) | `anomalydiffusion/models/ldm/text2img-large/model.ckpt` | 約 5 GB | https://ommer-lab.com/files/latent-diffusion/nitro/txt2img-f8-large/model.ckpt (README L101) |
| アノマリ生成 LDM の事前学習 ckpt | `anomalydiffusion/logs/anomaly-checkpoints/checkpoints/{spatial_encoder.pt, embeddings.pt}` | — | Google Drive (README L64) |
| マスク生成 LDM の事前学習 ckpt (per-anomaly) | `anomalydiffusion/logs/mask-checkpoints/<cat>-<ano>/checkpoints/embeddings.pt` (×73) | — | Google Drive (README L65) |
| U-Net 局在化 ckpt | `anomalydiffusion/checkpoints/localization/<obj>.pckl` | — | Google Drive (README L66) |
| 分類器 ckpt | `anomalydiffusion/checkpoints/classification/...` | — | Google Drive (README L67) |
| ResNet-34 imagenet 重み | (torchvision キャッシュ) | 約 80 MB | `pretrained=True` で自動取得 |
| LPIPS VGG 重み | (HF キャッシュ) | 約 50 MB | `lpips` ライブラリが自動取得 |

### 4.2 データセット

- **MVTec-AD**: 公式配布 (https://www.mvtec.com/company/research/datasets/mvtec-ad) — 約 5 GB。
- 期待レイアウト (`personalized.py:176-183`):
  ```
  $mvtec/
    <category>/
      train/good/*.png
      test/<anomaly>/*.png
      test/good/*.png         # run-mvtec.py:30 で除外
      ground_truth/<anomaly>/*_mask.png
  ```
- 73 通り `(category, anomaly)` は `name-anomaly.txt` の通り。

### 4.3 出力フォルダ (CWD = `anomalydiffusion/` 直下を想定)

| 用途 | パス | 生成タイミング |
|---|---|---|
| Stage 1 学習ログ | `logs/<run-name>/` | `main.py` 実行中 (PL TensorBoard logger) |
| マスク LDM ckpt | `logs/mask-checkpoints/<cat>-<ano>/checkpoints/` | `train_mask.py` |
| 生成マスク | `generated_mask/<cat>/<ano>/` | `generate_mask.py` (`generate_mask.py:117`) |
| 生成画像-マスクペア | `generated_dataset/<cat>/<ano>/{image,mask,image-mask,ori,recon}/` | `generate_with_mask.py` (`generate_with_mask.py:124`) |
| U-Net ckpt | `checkpoints/localization/<obj>.pckl` | `train-localization.py:148` |
| 分類器 ckpt | `checkpoints/classification/...` | `train-classification.py` |
| 評価結果 CSV | `result.csv` / `results.csv` | `test-localization.py` / `cal_ic_lpips.py` |

### 4.4 GPU / VRAM 要件 (実測なしの推定)

- **Stage 1 (`main.py`)**: 1.4B-param LDM のフルファインチューニング。bs=4, fp32, 256×256 で **20–30 GB VRAM** クラスを想定 → **RTX 3060 Laptop 6 GB では現実的に不可**。代替策は §5、§7、§8 を参照。
- **Stage 2-a (`train_mask.py`)**: モデルは Stage 1 と同骨格だが Textual Inversion 寄りで学習対象が小さいので相対的に軽い。それでも >12 GB は確実。
- **Stage 2-b/c (`generate_mask.py` / `generate_with_mask.py`)**: 推論のみ、bs=8。fp16 にできれば 8–10 GB 程度に収まる可能性。fp32 のままでは 6 GB は厳しい。
- **Stage 3 (`train-localization.py`)**: U-Net 256×256, bs=8 → **3–4 GB** で動く想定。RTX 3060 Laptop でも実行可能。
- **Stage 4 (`train-classification.py`)**: ResNet-34 → **<2 GB**。ローカル可。
- **IC-LPIPS**: 評価のみ → <2 GB。

---

## 5. Environment Strategy

### 5.1 基本方針 (既存 Python 環境を壊さない)

1. **conda (Miniforge/Miniconda) を別ドライブまたはユーザディレクトリに導入** し、`anomalydiffusion` 専用の隔離環境を作る。`where conda` が無効だった (§3.3) ので、まずは Miniforge3 を `C:\Users\seong\miniforge3` 等にユーザインストール推奨。
2. グローバル Python (`C:\Users\seong\AppData\Local\Microsoft\WindowsApps\python.exe` ; これは Microsoft Store のスタブ) には何も触らない。
3. 環境作成は **`environment.yaml` をそのまま使わず**、まず空の py3.8 環境を作って **PyTorch を CUDA 11.8 ビルドで pip 経由インストール** し、残りを手動で揃える。理由: `cudatoolkit=11.3` は EOL 状態で conda チャネルから消えつつあり、driver 595.97 は新しい CUDA ランタイムも全部互換なので 11.8 / 12.1 のほうが手に入りやすい。
4. `basicsr==1.4.2` と最新 torchvision の互換問題を踏むので、**torchvision は 0.13.1 (旧 API が残っている版) で固定** する。
5. インストールは「最小コア → サンプル実行 → 不足を都度追加」の段階的方式。一括で全部入れない。

### 5.2 推奨インストール順序 (案、未実施)

```powershell
# 0) Miniforge3 をユーザインストール (一度きり)。conda init powershell。

# 1) 環境作成 (まだ作らない、Step 3 まで承認後に実行)
conda create -n anomalydiffusion python=3.8.5

# 2) コアのみ (PyTorch + 関連)
conda activate anomalydiffusion
pip install torch==1.12.1+cu113 torchvision==0.13.1+cu113 --extra-index-url https://download.pytorch.org/whl/cu113

# 3) PL 系 (バージョン pin)
pip install pytorch-lightning==1.5.0 omegaconf==2.1.1 torchmetrics==0.6.0 einops==0.3.0

# 4) Vision / Diffusion 系
pip install transformers==4.19.2 huggingface_hub==0.10.1 tokenizers==0.12.1
pip install kornia==0.6.0 open_clip_torch==2.0.2 timm==0.6.12 invisible-watermark
pip install albumentations==1.3.0 imageio==2.9.0 imageio-ffmpeg==0.4.2

# 5) OpenCV (Windows + py3.8 で wheel が出ているバージョンを優先)
pip install opencv-contrib-python==4.5.5.64

# 6) その他
pip install scikit-learn tensorboard tqdm safetensors==0.2.7 prettytable==3.6.0 addict==2.4.0
pip install lpips                # cal_ic_lpips 用
pip install basicsr==1.4.2       # ⚠ 失敗時は §7 の workaround 参照
```

### 5.3 共有ドライブ (OneDrive) からの分離

リポジトリは OneDrive 配下にある。**学習中の `logs/` と `generated_dataset/` は OneDrive 同期から除外**することを強く推奨 (同期ロックで I/O 失敗が起きる)。例: 出力先を `D:\anomalydiffusion-runs\` 等にシンボリックリンクで逃がす。

---

## 6. Execution Commands

すべて CWD = `anomalydiffusion/` 配下で実行する前提。Linux 用に書かれた README コマンドを Windows / PowerShell 用に書き直したもの。**実行はまだしない**。

### 6.1 Stage 1: アノマリ生成 LDM 学習

```powershell
$env:CUDA_VISIBLE_DEVICES = "0"
python main.py `
  --spatial_encoder_embedding `
  --data_enhance `
  --base configs/latent-diffusion/txt2img-1p4B-finetune-encoder+embedding.yaml `
  -t `
  --actual_resume models/ldm/text2img-large/model.ckpt `
  -n test --gpus 0, `
  --init_word anomaly `
  --mvtec_path "D:\datasets\mvtec_anomaly_detection"
```

### 6.2 Stage 2: マスク学習 + ペア生成 (フル sweep)

```powershell
python run-mvtec.py --data_path "D:\datasets\mvtec_anomaly_detection"
# texture 系のみ (例: wood/color, leather/color, carpet/color, tile/oil) を別ループにして --adaptive_mask を付ける
```

> ⚠ `run-mvtec.py:31` の `os.system('CUDA_VISIBLE_DEVICES=%d python ...')` は **Linux 用シェル構文**。Windows では `set CUDA_VISIBLE_DEVICES=0 && python ...` に書き換える必要がある (§7.5)。

### 6.3 Stage 2 (Single-pair デバッグ) — full sweep が重すぎる場合

```powershell
$env:CUDA_VISIBLE_DEVICES = "0"
python train_mask.py --mvtec_path "D:\datasets\mvtec_anomaly_detection" `
  --base configs/latent-diffusion/txt2img-1p4B-finetune.yaml `
  -t --actual_resume ./models/ldm/text2img-large/model.ckpt `
  -n test --gpus 0, --init_word crack `
  --sample_name=capsule --anomaly_name=crack
python generate_mask.py --data_root "D:\datasets\mvtec_anomaly_detection" `
  --sample_name=capsule --anomaly_name=crack
python generate_with_mask.py --data_root "D:\datasets\mvtec_anomaly_detection" `
  --sample_name=capsule --anomaly_name=crack
```

### 6.4 Stage 3: U-Net 学習・評価

```powershell
python train-localization.py `
  --generated_data_path "D:\anomalydiffusion-runs\generated_dataset" `
  --mvtec_path "D:\datasets\mvtec_anomaly_detection" `
  --sample_name capsule        # 全カテゴリは "all"
python test-localization.py `
  --mvtec_path "D:\datasets\mvtec_anomaly_detection" `
  --checkpoint_path checkpoints/localization
```

### 6.5 Stage 4: 分類器 学習・評価

```powershell
python train-classification.py `
  --mvtec_path "D:\datasets\mvtec_anomaly_detection" `
  --generated_data_path "D:\anomalydiffusion-runs\generated_dataset"
python test-classification.py `
  --mvtec_path "D:\datasets\mvtec_anomaly_detection" `
  --generated_data_path "D:\anomalydiffusion-runs\generated_dataset"
```

### 6.6 IC-LPIPS

```powershell
python cal_ic_lpips.py `
  --mvtec_path "D:\datasets\mvtec_anomaly_detection" `
  --gen_path "D:\anomalydiffusion-runs\generated_dataset"
```

---

## 7. Risk Analysis

### 7.1 古いライブラリ互換性

| リスク | 内容 | 兆候 | 対応 |
|---|---|---|---|
| `pytorch-lightning==1.5.0` | `from pytorch_lightning.utilities.distributed import rank_zero_only` (`main.py:18`) — PL ≥1.7 では削除済み | `ImportError: cannot import name 'rank_zero_only' from 'pytorch_lightning.utilities.distributed'` | 1.5.0 を pin (`pip install pytorch-lightning==1.5.0`)。新しい PL を使うなら `from pytorch_lightning.utilities.rank_zero` に書き換え |
| `transformers==4.19.2` | `huggingface_hub` の API 変化で起動時クラッシュ | `ImportError: cannot import name 'cached_download'` 等 | `huggingface_hub==0.10.1`, `tokenizers==0.12.1` を併せて pin |
| `basicsr==1.4.2` | `from torchvision.transforms.functional_tensor import rgb_to_grayscale` が新 torchvision で削除 | `ModuleNotFoundError: torchvision.transforms.functional_tensor` | torchvision 0.13.1 を pin (削除前)。または `basicsr` を使わず済む経路を確認 |
| `omegaconf==2.1.1` | py3.10+ で互換崩壊 | `dataclass` 系の TypeError | py3.8 を維持 |
| `opencv-contrib-python==4.3.0.36` | Windows + py3.8 用 wheel が PyPI に残っているか不確実 | pip install で wheel が見つからない | `4.5.5.64` 等の近接バージョンに緩める |

### 7.2 パス指定の問題 (ハードコード)

- `generate_mask.py:106` `txt2img-1p4B-finetune.yaml` を CWD 相対で読む → 必ず `anomalydiffusion/` 直下から実行すること
- `generate_mask.py:110` `logs/mask-checkpoints/<sample>-<anomaly>/checkpoints/embeddings.pt` 固定
- `generate_with_mask.py:109,118-120` `logs/anomaly-checkpoints/checkpoints/{spatial_encoder.pt, embeddings.pt}` 固定
- `cal_ic_lpips.py:34` 元画像を `'%03d.png' % k` でアクセス — MVTec-AD のファイル名規約 (`000.png`, `001.png`, ...) に依存
- `personalized.py:158` `name-anomaly.txt` を相対パスで開く

### 7.3 CUDA / PyTorch バージョン問題

- conda チャネルからの `cudatoolkit=11.3` 取得は失敗しやすい (アーカイブ送り)。**pip で `+cu113` または `+cu118` ビルドを取得する**ほうが確実。
- driver 595.97 (CUDA 13.2) は CUDA 11.x ランタイムと互換 (forward compatible) なので driver 側は問題なし。
- StyleGAN2 op (`ldm/models/psp_encoder/stylegan2/op/upfirdn2d.py:8`) が `torch.utils.cpp_extension.load(...)` で **初回起動時に MSVC + nvcc を呼んで JIT コンパイル**する。ホストに **MSVC Build Tools (cl.exe)** と **NVIDIA CUDA Toolkit** が無いと失敗する。
- VRAM 6 GB の RTX 3060 Laptop では Stage 1 の bs=4 学習はほぼ不可。bs=1 + gradient checkpointing でも怪しい。**Stage 1 は配布済み ckpt をダウンロードして再学習をスキップする運用**が現実解。

### 7.4 データセット形式

- MVTec-AD は 70 種類以上のサブセットで構成され、`ground_truth/<anomaly>/` のマスクが `_mask.png` サフィックスを持つカテゴリと持たないカテゴリがある (近年の配布版で揃えられたが、古いミラーは要注意)。
- `personalized.py:182-183` は `os.listdir` の素直なソートに依存。Windows と Linux でソート順が異なる可能性あり。
- `cal_ic_lpips.py:34` は `%03d.png` 名前を仮定 — MVTec-AD 公式配布はこの命名で OK。

### 7.5 Windows 固有

| 項目 | 内容 | 影響箇所 |
|---|---|---|
| `os.system('CUDA_VISIBLE_DEVICES=%d python ...')` | 環境変数のインライン代入は POSIX 構文 | `run-mvtec.py:31-39` (フル sweep が **そのままでは動かない**) |
| `num_workers=16` | Windows ではプロセス数増で OOM/起動遅延 | `train-classification.py:60` |
| `num_workers=batch_size*2` | 同上 | `main.py:279`, `train_mask.py:267` |
| OneDrive 同期 | 学習中の write-heavy ワークロードでファイルロック競合 | `logs/`, `generated_*/` |
| パス区切り | 大半は `os.path.join` を使っており OK | — |
| シンボリックリンク権限 | dataset を別ドライブからリンクする場合に必要 | — |
| StyleGAN2 op | MSVC Build Tools + Windows SDK + CUDA Toolkit が必要 | `ldm/models/psp_encoder/stylegan2/op/` |

---

## 8. Step-by-Step Plan

> **凡例**: `[x]` = 実行完了 / `[ ]` = 未実行・将来 TODO / `[~]` = 部分実施または別経路で達成
> 実行検証日: 2026-05-02 〜 05-03 (path (a) → (b))

### Step 1 — 環境確認 (実装変更ナシ、コマンド実行のみ)

- [x] `nvidia-smi` を再確認 → RTX 3060 Laptop 6 GB / driver 595.97 / CUDA 13.2
- [x] `where conda` / `conda --version` を確認 → **Anaconda 24.11.0 が `C:\Users\seong\anaconda3\` に既存** (PATH 上ではなかった)
- [x] `python --version` を確認 → グローバルは Python 3.13 (Microsoft Store 経由)、別途 conda の Python あり
- [x] MSVC Build Tools の有無を確認 → **VS Community (NativeDesktop / VC.Tools.x86.x64) インストール済**, `C:\Program Files\Microsoft Visual Studio\18\Community`
- [x] CUDA Toolkit (nvcc) の有無を確認 → **CUDA 12.8 完全インストール済**。CUDA 11.8 は cuDNN のみ (Toolkit 不在)。cu113 torch + cu128 nvcc は `--allow-unsupported-compiler` でビルド可能
- [x] MVTec-AD のダウンロード場所を決める → **既存: `C:\Datasets-rev002\01.MVTEC_Anomaly_Detection`** (15 標準カテゴリ + 7 派生)

### Step 2 — 仮想環境作成 (まだ依存は入れない)

- [~] Miniforge3 をユーザインストール → **不要** (Anaconda 24.11.0 既存利用)
- [x] `conda create -n Anomalydiffusion python=3.8.5 pip -y`
- [x] `conda activate Anomalydiffusion` (実運用は `conda run -n Anomalydiffusion ...` でラップ)
- [x] 隔離確認 → `C:\Users\seong\anaconda3\envs\Anomalydiffusion\python.exe`, Python 3.8.5, pip 24.2

### Step 3 — 依存関係インストール (段階的)

§5.2 の順序で **段階的に** 実施した。各段階で smoke import 確認:

- [x] PyTorch 後: `torch 1.12.1+cu113`, `cuda True`, `device RTX 3060 Laptop GPU`
- [x] PL 後: `PL 1.5.0`, `rank_zero_only OK`, `omegaconf OK`
- [x] transformers 後: `transformers 4.19.2`, `BertTokenizer OK` (`huggingface_hub==0.10.1`, `tokenizers==0.12.1` を併せて pin)
- [x] basicsr 後: `basicsr 1.4.2 ok` (`torchvision 0.13.1` キープが効いた。`functional_tensor.rgb_to_grayscale` も OK)
- [x] lpips 後: `lpips 0.1.4 ok`
- [x] **追加で必要だった暗黙依存**: `imgaug`, `taming-transformers-rom1504`, `clip` (git from openai/CLIP), `ninja`, `gdown`, `pillow<10`
- [x] **OpenCV 衝突対処**: `opencv-python` を完全削除し `opencv-contrib-python==4.5.5.64` 単体に統一。`imgaug` install で再導入されたら都度 `pip uninstall -y opencv-python` → contrib を `--no-cache-dir` で再インストール
- [x] **`lmdb`**: `pip install --only-binary lmdb lmdb` (prebuilt wheel)
- [x] **`webdataset`**: パイプラインで未使用なので削除

### Step 4 — 最小サンプル実行 (Stage 1 は再学習せず、配布 ckpt を使う想定)

- [x] LDM bootstrap ckpt → `models/ldm/text2img-large/model.ckpt` (5.73 GB) 取得済
  - **元 URL `ommer-lab.com/.../txt2img-f8-large/model.ckpt` は 404**
  - 代替: HF mirror `https://huggingface.co/multimodalart/compvis-latent-diffusion-text2img-large/resolve/main/txt2img-f8-large.ckpt`
- [x] `logs/anomaly-checkpoints/checkpoints/{spatial_encoder.pt (1.42 GB), embeddings.pt (4.5 MB)}` 取得済
  - gdown は `logs/anomaly-checkpoints/` 直下に配置するので **`checkpoints/` サブフォルダへ手動移動が必要**
- [x] `(capsule, crack)` のマスク ckpt を `logs/mask-checkpoints/capsule-crack/checkpoints/embeddings.pt` (84 KB) に配置
  - gdown 親フォルダ DL は途中で abuse-protection で失敗するが、必要な subfolder が取得済なら OK
- [~] モデルロード単体テストは省略 → 直接 `generate_mask.py` 実行で兼ねた (StyleGAN2 op JIT コンパイル成功を確認済)
- [x] **U-Net localization ckpt (15 × 113 MB)** を `checkpoints/localization/*.pckl` にダウンロード (path-a 評価用)

### Step 5 — 推論テスト (Stage 2-b/c の単一ペアのみ)

- [x] `generate_mask.py --sample_name=capsule --anomaly_name=crack` 実行 → `generated_mask/capsule/crack/{0..3}.jpg` 生成完了 (約 3 分/サンプル)
- [x] `generate_with_mask.py --sample_name=capsule --anomaly_name=crack` 実行 → `generated_dataset/capsule/crack/{image,mask,image-mask,ori,recon}/{0..3}.jpg` 生成完了 (約 6 分/サンプル)
- [x] 出力検証: `image-mask/0.jpg` で正常 capsule に意味的に正しい crack 欠陥 + 正確な localization mask を確認
- [x] **OOM 対策必須だった** (Step 7 行きにせず実施): `bs=8` → `bs=1`(generate_mask) / `bs=2`(generate_with_mask), `cnt>500` → `cnt>3`, sample loop 末尾に `torch.cuda.empty_cache()` 挿入。これで 35s/it → 1.78 s/it に改善
- [x] **JIT コンパイル対策**: VS 18 (cl 14.50) を CUDA 12.8 が拒否 → `fused_act.py` / `upfirdn2d.py` の `load()` に `extra_cuda_cflags=['--allow-unsupported-compiler']` を追加
- [x] **MSVC env 連携**: `vcvars64.bat` + `conda activate` を chain した `C:\Users\seong\AppData\Local\Temp\run_anomaly.bat` ラッパで起動

### Step 6 — 学習 / 評価の再現 (軽量側から)

- [x] **6a. Stage 3 (U-Net) 評価** — 配布 ckpt + MVTec-AD 全 15 カテゴリで `test-localization.py --sample_name all` を実行
  - 結果 (`anomalydiffusion/result.csv`):
    | Mean | AUROC-I | AP-I | AUROC-P | AP-P | AU-PRO |
    |---|---|---|---|---|---|
    | 15-cat | **96.9 %** | 97.1 % | **97.0 %** | 77.3 % | 90.2 % |
  - **`unet_utils/data_loader.py:60` をパッチ済**: `'mvtec' in img_path` → `'mvtec' in img_path.lower()` (大文字パスへの対応)
  - README 表記 `--generated_data_path=$path_to_mvtec` は誤りで、正しくは `--mvtec_path` (`test-localization.py:151`)
- [ ] **6a-train**: `train-localization.py` 自前学習は未実行 (配布 generated_dataset が必要、未取得)
- [ ] **6b. Stage 4 (分類器)** 未実行 (path (a)/(b) のスコープ外で deferred)
- [~] **6c. Stage 1 (LDM 再学習)** — VRAM 6 GB では再現不可と判定。**配布 anomaly-checkpoints をそのまま使う運用** で固定
- [ ] **6d. Stage 2 sweep (`run-mvtec.py`)** — Windows 非対応 (`os.system('CUDA_VISIBLE_DEVICES=%d python ...')` は POSIX 構文)。単一ペア実行で代替済 (Step 5)。フル sweep が必要なら `subprocess.run` + 環境 dict に書き換えた Windows ラッパが要

### Step 7 — 自分のライブラリへ組み込むための整理

- [ ] エントリスクリプトのハードコードパスを引数化するラッパ (本体は触らずラッパで覆う)
- [ ] `run-mvtec.py` の `os.system` を `subprocess.run` + 環境変数 dict に置き換えた Windows 互換ラッパを別ファイルで書く
- [x] 必要な依存・既知の罠をまとめた `01.reports/how_to_generate_anomaly_image.md` を作成 (再現性向上)
- [x] プロジェクト全体ガイドを `CLAUDE.md` に集約 (Working Windows setup, JIT 設定, ローカルパッチ一覧)
- [ ] `requirements-anomalydiffusion.txt` (動作確認済バージョン) を 00.docs に整備
- [ ] `docker/` または WSL2 への移植を別案として検討 (Stage 1 を別 GPU で動かす場合)

---

## 9. TODO / Questions

### 9.1 ユーザに確認した事項 (回答済)

- [x] **Stage 1 LDM 再学習はやるか?** → ユーザ回答 (a)→(b) により **配布 ckpt 利用で確定**。再学習はスコープ外
- [x] **MVTec-AD のサブセット範囲** → 単一ペア `(capsule, crack)` で proof-of-concept 完了。フル sweep はスコープ外
- [~] **WSL2 利用は OK か?** → 未確認だが Windows native で path (a)→(b) は完走したため不要
- [x] **OneDrive 直下で動かしてよいか** → 動作した (生成出力は数 MB 規模なので競合せず)。フル sweep 時は別ドライブ推奨
- [x] **既存の Python 環境のバージョン** → グローバルは Python 3.13 (Microsoft Store)、別途 Anaconda 24.11.0 (`C:\Users\seong\anaconda3\`)
- [x] **MSVC Build Tools / CUDA Toolkit のインストール権限** → 既にインストール済 (VS 18 Community + CUDA 12.8)。新規導入不要

### 9.2 解明された事項

- [x] **`unet_utils/data_loader.py` の `MVTec_Anomaly_Detection`** — `<gen>/<sample>/<anomaly>/{image, mask}/<i>.jpg` を読む。`image-mask/`, `ori/`, `recon/` は使わない (`data_loader.py:89-90` 参照)
- [x] **`embedding_manager2.py` の StyleGAN2 op JIT 頻度** — モジュール import 時に 1 度だけコンパイル (`upfirdn2d.py:8`, `fused_act.py:8` での `load()` 呼び出し)。**`embedding_manager.py` (オリジナル) も同じく psp_encoders を import するため、両方の YAML パスで JIT が必要**
- [x] **`basicsr==1.4.2` の利用箇所** — `albumentations` の依存にぶら下がる。直接 import してはいないが、`functional_tensor.rgb_to_grayscale` 経由で必要
- [x] **`ddim.py` の fp16/autocast** — オリジナルのままでは fp32 のみ。`model.half()` 化は spatial encoder と BERT の互換性で要検証 (本実行ではやらず)
- [x] **`generate_with_mask.py` の bs 削減箇所** — `dataloader = DataLoader(dataset, batch_size=8, ...)` 1 行 + `cnt>500` 1 行。`bs=1` は spatial encoder の Conv2d で `[1, 256, 256, 256]` の shape エラーが出るため **`bs≥2` 必須**

### 9.3 配布リンクの生存確認 (実施結果)

- [x] LDM bootstrap (README 本文) — **死亡**。`ommer-lab.com/.../txt2img-f8-large/model.ckpt` は 404 (Wayback にもアーカイブなし)
- [x] anomaly-checkpoints (README L64) — **生存**, gdown で完全取得可能
- [~] mask-checkpoints (README L65) — **部分生存**, gdown フル DL は途中で abuse-protection に当たり失敗。個別 subfolder 取得は可能
- [x] localization-checkpoints (README L66) — **生存**, gdown で 15 ckpt 全 DL 可能
- [ ] classification-checkpoints (README L67) — 未取得 (path-a/b スコープ外)

### 9.4 残り TODO (将来作業)

- [ ] Stage 3 自前学習 (`train-localization.py`) — generated_dataset が必要。配布データ取得 or 自前生成 (時間がかかる)
- [ ] Stage 4 (`train-classification.py`, `test-classification.py`) 動作確認
- [ ] `cal_ic_lpips.py` 実行で IC-LPIPS を測定
- [ ] `run-mvtec.py` の Windows ラッパ作成 (os.system → subprocess.run)
- [ ] `requirements-anomalydiffusion.txt` (バージョン pin 済) を `00.docs/` に整備
- [ ] 自プロジェクトへの推論ライブラリ化 (path d)

---

## 10. Next Action

path (a) → (b) **完走**。次の意思決定が必要:

1. **path (a) を完成形にするか** — Stage 3 train + Stage 4 train/test + IC-LPIPS の動作確認 (要 generated_dataset 配布データ DL)
2. **path (c) フル sweep に進むか** — `run-mvtec.py` の Windows ラッパ作成 + 別 GPU 用意 (本機 6 GB では非現実的)
3. **path (d) ライブラリ化に進むか** — 推論機能 (`generate_with_mask.py` 系) を自プロジェクトに組み込み可能な形に整理

ユーザの希望次第で次のアクションを決定。

---

## 11. 成果物 (このセッションで生成された物)

- `00.docs/anomalydiffusion_execution_plan.md` ← 本書
- `01.reports/how_to_generate_anomaly_image.md` — 異常画像生成手順
- `CLAUDE.md` — 動作確認済の Windows 環境構築・JIT 設定・ローカルパッチ一覧
- `README.md` (workspace root) — プロジェクト概要
- `anomalydiffusion/result.csv` — 全 15 カテゴリの test-localization 評価結果
- `anomalydiffusion/generated_mask/capsule/crack/{0..3}.jpg` — 生成済マスク
- `anomalydiffusion/generated_dataset/capsule/crack/{image,mask,image-mask,ori,recon}/{0..3}.jpg` — 生成済画像-マスクペア
- 起動ラッパ `C:\Users\seong\AppData\Local\Temp\run_anomaly.bat` (vcvars64 + conda activate を chain)

ローカルパッチ (本体ファイル):
- `anomalydiffusion/unet_utils/data_loader.py` — 大文字小文字対応
- `anomalydiffusion/ldm/models/psp_encoder/stylegan2/op/{fused_act,upfirdn2d}.py` — `--allow-unsupported-compiler`
- `anomalydiffusion/generate_mask.py` — bs=1, cnt>3, `empty_cache()`
- `anomalydiffusion/generate_with_mask.py` — bs=2, cnt>3, `empty_cache()`
3. 環境ベースラインが固まったら **Step 2 で隔離 conda 環境を作成**、そこから §5.2 の最小コアだけを入れる
4. **Stage 3 (U-Net) の単体動作** を最初の goal にする (軽量で、配布 generated dataset があればすぐ動かせるはず)
5. それが動いたら Stage 2 推論 (`generate_with_mask.py` で単一ペア)、最後に Stage 1 再学習の要否判断

> 本書の方針: **コード修正と大量インストールは行わない**。ハードコードされたパスや `os.system` を直す必要が出た段階で、ラッパファイル新設による迂回 (本体無改変) を優先する。
