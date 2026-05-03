# 489.Synthetic_Data / 02.AnomalyDiffusion

[AnomalyDiffusion](https://github.com/sjtuplayer/anomalydiffusion) (AAAI 2024) を Windows + RTX 3060 Laptop (6 GB VRAM) で動かすための研究用ワークスペース。Few-shot diffusion で MVTec-AD の異常画像を合成し、検出/局在/分類モデルを学習・評価する。

検証日: 2026-05-03 / `(capsule, crack)` の単一ペア生成と 15 カテゴリ U-Net 評価まで動作確認済。

---

## ディレクトリ構成

```
02.AnomalyDiffusion/
├── README.md                    ← 本ファイル (workspace のエントリポイント)
├── CLAUDE.md                    ← Claude Code 用の動作ガイド (working setup, JIT 設定, 適用済パッチ)
├── anomalydiffusion/            ← upstream コード (独立 git, AAAI 2024 リポジトリ)
│   ├── main.py / train_mask.py
│   ├── generate_mask.py / generate_with_mask.py
│   ├── train-localization.py / test-localization.py
│   ├── train-classification.py / test-classification.py
│   ├── cal_ic_lpips.py
│   ├── run-mvtec.py             ← Linux 専用オーケストレータ (Windows 不可)
│   ├── configs/, ldm/, taming/, unet_utils/, scripts/
│   ├── models/ldm/text2img-large/model.ckpt   ← LDM bootstrap (5.7 GB)
│   ├── logs/anomaly-checkpoints/checkpoints/  ← spatial_encoder.pt + embeddings.pt
│   ├── logs/mask-checkpoints/<sample>-<anomaly>/checkpoints/embeddings.pt
│   ├── checkpoints/localization/<obj>.pckl    ← U-Net 配布 ckpt
│   ├── generated_mask/<sample>/<anomaly>/     ← Stage 2-b 出力
│   ├── generated_dataset/<sample>/<anomaly>/{image,mask,...}/  ← Stage 2-c 出力
│   └── result.csv               ← test-localization の評価結果
├── 00.docs/
│   └── anomalydiffusion_execution_plan.md   ← 計画書 (環境構築・依存・リスク・実行ステップ)
├── 01.reports/
│   └── how_to_generate_anomaly_image.md     ← 異常画像生成の手順書
└── skills/                      ← Claude Code 用ローカルスキル
    ├── karphathy-guidelines/
    └── tomomi-gui-style/
```

---

## 何をするプロジェクトか

AnomalyDiffusion は 4 段の pipeline:

1. **Stage 1** — アノマリ生成 LDM をファインチューン (1.4B-param, MVTec-AD 各 (category, anomaly) で学習)
2. **Stage 2** — マスク生成 LDM 学習 → マスクをサンプル → 画像-マスクペアをサンプル
3. **Stage 3** — 生成データで DRAEM 系 U-Net (`DiscriminativeSubNetwork`) を学習し、画像/ピクセル AUROC・AP・AU-PRO を評価
4. **Stage 4** — 生成データで ResNet-34 異常クラス分類器を学習・評価

このワークスペースの目的は **Stage 1 を再学習せず**、配布済み checkpoint を使って Stage 2 の生成と Stage 3 の評価を再現すること。

---

## 実行環境

| 項目 | 値 |
|---|---|
| OS | Windows 11 Home |
| GPU | NVIDIA GeForce RTX 3060 Laptop (6 GB VRAM) |
| Driver | 595.97 (CUDA 13.2) |
| CUDA Toolkit | v11.8 (cuDNN のみ) + **v12.8** (フル) |
| MSVC | VS 2022 Community (`vcvars64.bat` at `C:\Program Files\Microsoft Visual Studio\18\Community\VC\Auxiliary\Build\vcvars64.bat`) |
| conda | Anaconda 24.11.0 (`C:\Users\seong\anaconda3\`) |
| Python env | `Anomalydiffusion` (Python 3.8.5) — 既存 6 環境とは独立 |
| MVTec-AD | `C:\Datasets-rev002\01.MVTEC_Anomaly_Detection\` |
| 起動ラッパ | `C:\Users\seong\AppData\Local\Temp\run_anomaly.bat` (vcvars64 + conda activate を chain) |

詳細は [`CLAUDE.md`](CLAUDE.md) の "Working Windows setup" セクション参照。

---

## クイックスタート

### 1) 環境構築済みの場合 — 動作確認 (約 1 分)

15 カテゴリ U-Net 評価 (Stage 3):

```powershell
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat test-localization.py `
    --mvtec_path "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
    --checkpoint_path checkpoints/localization --sample_name all
```

期待される結果 (`anomalydiffusion/result.csv`):
- Mean AUROC-Image: **96.9%**
- Mean AUROC-Pixel: **97.0%**
- Mean AU-PRO: **90.2%**

### 2) 単一ペアの異常画像生成 — `(capsule, crack)` (約 30-40 分)

```powershell
# Stage 2-b: マスク生成 (約 3 分/サンプル, 4 マスク)
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat generate_mask.py `
    --data_root "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
    --sample_name capsule --anomaly_name crack

# Stage 2-c: 異常画像-マスクペア生成 (約 6 分/サンプル, 4 ペア)
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat generate_with_mask.py `
    --data_root "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
    --sample_name capsule --anomaly_name crack
```

出力: `anomalydiffusion/generated_dataset/capsule/crack/{image,mask,image-mask,ori,recon}/{0..3}.jpg`

別のペアを試す場合は [`01.reports/how_to_generate_anomaly_image.md`](01.reports/how_to_generate_anomaly_image.md) を参照。

### 3) ゼロから環境構築する場合

[`CLAUDE.md`](CLAUDE.md) の "Working Windows setup" 全工程に従う。あるいは [`00.docs/anomalydiffusion_execution_plan.md`](00.docs/anomalydiffusion_execution_plan.md) §8 (Step-by-Step Plan) を順に実施。

---

## 重要な制約

| 制約 | 理由 | 対処 |
|---|---|---|
| **Stage 1 は本機で再学習不可** | 1.4B-param LDM の fp32 学習は ≥24 GB VRAM 必要 | 配布 anomaly-checkpoints をそのまま使う (本ワークスペースの方針) |
| **`run-mvtec.py` フル sweep は Windows ネイティブ不可** | `os.system('CUDA_VISIBLE_DEVICES=%d python ...')` が POSIX 構文 | 単一ペア実行で代替 / 必要なら `subprocess.run` ラッパを別途書く |
| **生成は 6 GB VRAM ぎりぎり** | 1 サンプル ≈ 3-6 分、500 サンプル × 73 ペアは非現実的 | 必要ペアに絞る or 別 GPU (A100/V100) に逃がす |
| **upstream の元 LDM URL が 404** | `ommer-lab.com/.../txt2img-f8-large/model.ckpt` 死亡 | HF mirror `multimodalart/compvis-latent-diffusion-text2img-large` から取得 |

---

## 適用済みローカルパッチ (`anomalydiffusion/` 配下、復元しないこと)

| ファイル | 修正内容 |
|---|---|
| `unet_utils/data_loader.py:60` | `'mvtec' in img_path` → `'mvtec' in img_path.lower()` (大文字パス対応) |
| `ldm/models/psp_encoder/stylegan2/op/fused_act.py` | `load(...)` に `extra_cuda_cflags=['--allow-unsupported-compiler']` (cu128 nvcc + 新 MSVC 対応) |
| `ldm/models/psp_encoder/stylegan2/op/upfirdn2d.py` | 同上 |
| `generate_mask.py` | `batch_size=1`, `cnt>3`, sample loop 末尾に `del + torch.cuda.empty_cache()` (VRAM 6 GB 対応) |
| `generate_with_mask.py` | `batch_size=2`, `cnt>3`, sample loop 末尾に `del + torch.cuda.empty_cache()` |

別 GPU で大量生成する場合は `bs` と `cnt` を upstream のオリジナル値に戻す。

---

## ドキュメント・成果物

- [`CLAUDE.md`](CLAUDE.md) — Claude Code 用の動作ガイド (環境構築・JIT 設定・パッチ一覧・コマンド集)
- [`00.docs/anomalydiffusion_execution_plan.md`](00.docs/anomalydiffusion_execution_plan.md) — 計画書 (リポジトリ調査結果 / 依存リスク / Step-by-Step 実行ログ)
- [`01.reports/how_to_generate_anomaly_image.md`](01.reports/how_to_generate_anomaly_image.md) — 異常画像生成の手順書 (単一ペア / 異なるペア / 大量生成への拡張 / トラブルシューティング表)
- `anomalydiffusion/result.csv` — 15 カテゴリの test-localization 評価結果
- `anomalydiffusion/generated_mask/capsule/crack/` — 生成済マスク (4 枚)
- `anomalydiffusion/generated_dataset/capsule/crack/` — 生成済画像-マスクペア (4 ペア)

---

## 引用

```bibtex
@inproceedings{hu2023anomalydiffusion,
  title={AnomalyDiffusion: Few-Shot Anomaly Image Generation with Diffusion Model},
  author={Hu, Teng and Zhang, Jiangning and Yi, Ran and Du, Yuzhen and Chen, Xu and Liu, Liang and Wang, Yabiao and Wang, Chengjie},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  year={2024}
}
```

upstream リポジトリ: https://github.com/sjtuplayer/anomalydiffusion
論文: [arXiv:2312.05767](https://arxiv.org/abs/2312.05767)
