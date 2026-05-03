# 異常画像生成手順 (How to Generate Anomaly Image)

検証日: 2026-05-03 / Windows 11 / RTX 3060 Laptop (6 GB VRAM) / `Anomalydiffusion` conda env

`AnomalyDiffusion` (AAAI 2024) で MVTec-AD の任意 `(category, anomaly)` ペアに対し合成異常画像 + 対応マスクを生成する手順。Stage 1 (LDM 再学習) はスキップし、配布済みチェックポイントを利用する。

---

## 0. 前提

- conda env `Anomalydiffusion` (Python 3.8.5) が構築済み (構築方法は `../CLAUDE.md` の "Working Windows setup" を参照)
- MVTec-AD が `C:\Datasets-rev002\01.MVTEC_Anomaly_Detection\<category>\` に標準レイアウトで配置済み
- 起動ラッパ `C:\Users\seong\AppData\Local\Temp\run_anomaly.bat` が存在 (vcvars64.bat + conda activate を chain)
- 以下のコード修正がローカル適用済み:
  - `unet_utils/data_loader.py` 大文字小文字対応
  - `ldm/models/psp_encoder/stylegan2/op/{fused_act,upfirdn2d}.py` に `--allow-unsupported-compiler`
  - `generate_mask.py`, `generate_with_mask.py` の bs ダウンサイズ + `empty_cache()`

---

## 1. 必要なチェックポイント

| ファイル | 配置先 | 容量 | 取得元 |
|---|---|---|---|
| LDM bootstrap | `anomalydiffusion/models/ldm/text2img-large/model.ckpt` | 約 5.7 GB (fp32) / 3 GB (fp16) | HF mirror `https://huggingface.co/multimodalart/compvis-latent-diffusion-text2img-large/resolve/main/txt2img-f8-large.ckpt` (元の `ommer-lab.com` URL は 404) |
| Anomaly model | `anomalydiffusion/logs/anomaly-checkpoints/checkpoints/{embeddings.pt, spatial_encoder.pt}` | 約 1.4 GB | README L64 の Google Drive (`gdown --folder`) — DL 後 `checkpoints/` サブフォルダに移動が必要 |
| Mask model (per anomaly) | `anomalydiffusion/logs/mask-checkpoints/<sample>-<anomaly>/checkpoints/embeddings.pt` | 約 84 KB / pair | README L65 の Google Drive (`gdown --folder`) |

ダウンロード例 (PowerShell, conda env 有効):

```powershell
# 1. LDM bootstrap (HF mirror — 元 URL は 404)
$ldmDir = "anomalydiffusion\models\ldm\text2img-large"
New-Item -ItemType Directory -Path $ldmDir -Force | Out-Null
curl.exe -L --fail --progress-bar `
  -o "$ldmDir\model.ckpt" `
  "https://huggingface.co/multimodalart/compvis-latent-diffusion-text2img-large/resolve/main/txt2img-f8-large.ckpt"

# 2. Anomaly checkpoints (gdown)
gdown --folder "https://drive.google.com/drive/folders/17SA6QWGH4Mxk4lTIDm2DpG0N3PcpWicl?usp=sharing" `
  -O anomalydiffusion\logs\anomaly-checkpoints
# DL 後、ファイルを checkpoints/ サブフォルダに移動
mkdir anomalydiffusion\logs\anomaly-checkpoints\checkpoints -Force
Move-Item anomalydiffusion\logs\anomaly-checkpoints\embeddings.pt      anomalydiffusion\logs\anomaly-checkpoints\checkpoints\
Move-Item anomalydiffusion\logs\anomaly-checkpoints\spatial_encoder.pt anomalydiffusion\logs\anomaly-checkpoints\checkpoints\

# 3. Mask checkpoints (gdown — 全 73 ペアでループ)
gdown --folder "https://drive.google.com/drive/folders/1LPJCd2dwocPHnA-Ex6d9aHFVk1JGHZ7Q?usp=sharing" `
  -O anomalydiffusion\logs\mask-checkpoints
# 注: gdown は途中で abuse-protection に当たって失敗することがあるが、
# 個別の <sample>-<anomaly>/ サブフォルダが取得済みであればそのペアは使用可能。
```

---

## 2. 単一ペア生成 (proof-of-concept, 推奨開始点)

`(capsule, crack)` を例に、2 段階で生成する。各段階は CWD = `anomalydiffusion/` で実行する必要がある (起動ラッパが `cd /d` を実施)。

### 2-a. マスク生成 — `generate_mask.py`

```powershell
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat generate_mask.py `
  --data_root "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
  --sample_name capsule `
  --anomaly_name crack
```

- 入力: MVTec の `capsule/train/good/*.png` + `logs/mask-checkpoints/capsule-crack/checkpoints/embeddings.pt`
- 内部: `txt2img-1p4B-finetune.yaml` (オリジナル EmbeddingManager) + DDIM 100 steps をループ
- 出力: `generated_mask/capsule/crack/0.jpg`, `1.jpg`, ... (二値マスク, 256x256)
- パッチ済み設定: `bs=1`, `cnt>3` (4 マスク取得時点で exit)
- 所要: 約 3 分/サンプル on RTX 3060 Laptop
- VRAM: 約 5.4 GB / 6 GB
- 初回のみ StyleGAN2 op の JIT コンパイル (約 1-2 分) が走る

### 2-b. 画像-マスクペア生成 — `generate_with_mask.py`

```powershell
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat generate_with_mask.py `
  --data_root "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
  --sample_name capsule `
  --anomaly_name crack
```

- 入力: MVTec の `capsule/train/good/*.png` + `generated_mask/capsule/crack/*.jpg` + `logs/anomaly-checkpoints/checkpoints/{spatial_encoder.pt, embeddings.pt}`
- 内部: `txt2img-1p4B-finetune-encoder+embedding.yaml` (spatial encoder 入り) + DDIM inpainting 200 steps
- 出力: `generated_dataset/capsule/crack/{image,mask,image-mask,ori,recon}/0.jpg`, `1.jpg`, ...
  - `image/` — 合成された異常画像 (256x256 RGB)
  - `mask/` — 対応するマスク
  - `image-mask/` — 画像とマスクを並べた可視化用
  - `ori/` — 元の正常画像
  - `recon/` — recon ベースライン
- パッチ済み設定: `bs=2`, `cnt>3` (4 ペア取得時点で exit)
  - **`bs=1` だと spatial encoder の Conv で shape エラー** が出る (`[1, 256, 256, 256]` を 3 channel と解釈)。`bs≥2` 必須。
- 所要: 約 6 分/サンプル on RTX 3060 Laptop
- VRAM: 約 5.8 GB / 6 GB

### 2-c. テクスチャ系 (`carpet`, `wood`, `leather`, `tile`) のみ `--adaptive_mask`

```powershell
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat generate_with_mask.py `
  --data_root "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
  --sample_name wood --anomaly_name color --adaptive_mask
```

構造系異常 (capsule/crack, capsule/squeeze 等) では `--adaptive_mask` を**外す**。間違えると生成品質が大幅に低下する。

判定基準 (upstream README より):
- **テクスチャ系** = `carpet`, `wood`, `leather`, `tile` の各 anomaly_type → `--adaptive_mask` ON
- **構造系** = `bottle`, `cable`, `capsule`, `grid`, `hazelnut`, `metal_nut`, `pill`, `screw`, `toothbrush`, `transistor`, `zipper` の各 anomaly_type → OFF

---

## 3. 出力例 (`generated_dataset/capsule/crack/image-mask/0.jpg`)

| Left half (image) | Right half (mask) |
|---|---|
| 正常 capsule (黒/赤の "500" pill) に **crack 欠陥が合成** された 256x256 画像 | crack を localize した二値マスク |

`image/` を分類器学習や segmentation 学習の正データに使う想定。`ori/` は元の正常画像、`recon/` は再構成ベースラインで、生成品質の visual sanity check に使える。

---

## 4. 異なるペアの生成

73 通りの `(category, anomaly)` ペアは `anomalydiffusion/name-anomaly.txt` に列挙されている。任意のペアに対し:

1. 対応する mask checkpoint が `logs/mask-checkpoints/<sample>-<anomaly>/checkpoints/embeddings.pt` に存在することを確認
2. 上記 2-a / 2-b の `--sample_name` `--anomaly_name` を差し替えて実行
3. テクスチャ系であれば `--adaptive_mask` を付与

例:

```powershell
# bottle + broken_large
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat generate_mask.py `
  --data_root "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
  --sample_name bottle --anomaly_name broken_large
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat generate_with_mask.py `
  --data_root "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
  --sample_name bottle --anomaly_name broken_large

# leather + color (texture)
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat generate_mask.py `
  --data_root "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
  --sample_name leather --anomaly_name color
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat generate_with_mask.py `
  --data_root "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
  --sample_name leather --anomaly_name color --adaptive_mask
```

---

## 5. 大量生成への拡張 (本機 6 GB VRAM では非現実的)

- **upstream の想定**: `cnt > 500` (1 ペアあたり 500 サンプル) × 73 ペア = 36,500 サンプル
- **本機での所要試算**: 約 6 min × 36,500 = 約 152 日 → **不可**
- **対処**:
  - 別 GPU (A100/V100, 24 GB+) に逃がす → bs を 8 に戻して数倍高速化
  - 必要なペアだけ絞る (例: 自分のドメインに近い `capsule, bottle, pill` だけ)
  - `cnt > N` の N を縮小 (例: 50 サンプル/ペア)
- 修正箇所:
  - `generate_mask.py`: `if cnt>3:` を元の `if cnt>500:` または希望値に戻す。`batch_size=1` も上げる。
  - `generate_with_mask.py`: `if cnt>3:` を戻す。`batch_size=2` も上げる。

---

## 6. トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| `Ninja is required to load C++ extensions` | ninja 未インストール | `pip install ninja` (env 内) |
| `cl.exe not in PATH` 系のエラー | vcvars64.bat 経由で起動していない | `run_anomaly.bat` ラッパを使う (直接 `python` は不可) |
| `--unsupported Microsoft Visual Studio version!` | nvcc が新しすぎる cl を拒否 | 既にパッチ済 (`extra_cuda_cflags=['--allow-unsupported-compiler']`) |
| `cv2.dnn.DictValue` AttributeError | `opencv-python` と `opencv-contrib-python` 共存 | `opencv-python` を uninstall、contrib のみ残す |
| `module 'PIL.Image' has no attribute 'LINEAR'` | Pillow >= 10 | `pip install "pillow<10"` |
| `module 'cv2' has no attribute 'INTER_NEAREST'` | uninstall で `cv2/` ディレクトリが破損 | `opencv-contrib-python` を `--no-cache-dir` で再インストール |
| `CUDA error: out of memory` (1 サンプル目で) | bs が大きすぎる、または `empty_cache()` 未挿入 | bs 下げる、サンプリング ループ末尾に `torch.cuda.empty_cache()` |
| `35 s/it` で異常に遅い DDIM | VRAM ぎりぎり、CPU↔GPU swap thrashing | bs を下げる (1 か 2)、`empty_cache()` を挿入 |
| `expected input[1, 256, 256, 256] to have 3 channels` | `generate_with_mask.py` で `bs=1` | `batch_size=2` 以上にする |
| `'mvtec' in img_path` 系の path 検出ミス | データセットのパス名が大文字 (`01.MVTEC_...`) | `unet_utils/data_loader.py` を `img_path.lower()` でパッチ済 |
| gdown が abuse-protection で途中失敗 | Drive のレートリミット | 必要なサブフォルダだけが揃っていれば続行可。gdown を `--remaining-ok` で再試行 |

---

## 7. 関連ファイル

- 計画書: `00.docs/anomalydiffusion_execution_plan.md`
- プロジェクトガイド: `CLAUDE.md` (working Windows setup, JIT 設定)
- 起動ラッパ: `C:\Users\seong\AppData\Local\Temp\run_anomaly.bat`
- 生成済みアーティファクト (verified):
  - `anomalydiffusion/generated_mask/capsule/crack/{0..3}.jpg`
  - `anomalydiffusion/generated_dataset/capsule/crack/{image,mask,image-mask,ori,recon}/{0..3}.jpg`
