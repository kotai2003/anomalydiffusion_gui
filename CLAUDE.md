# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This is a research workspace wrapping the upstream **AnomalyDiffusion** codebase (AAAI 2024, few-shot anomaly image generation with a latent diffusion model). The actual source code lives under `anomalydiffusion/`; the surrounding folders are workspace-specific:

- `anomalydiffusion/` — upstream code (own git repo at `anomalydiffusion/.git`). All commands below run from inside this directory.
- `00.docs/`, `01.reports/` — empty placeholders for project documentation and reports.
- `skills/` — local Claude skills (`karphathy-guidelines`, `tomomi-gui-style`).

## Environment

Built for Linux + CUDA, but this workspace runs on **Windows 11 / RTX 3060 Laptop (6 GB VRAM)**. Pinned to old versions and `environment.yaml` does not install cleanly on modern systems — use the working setup below.

### Working Windows setup (verified 2026-05)

- conda env: **`Anomalydiffusion`** (Python 3.8.5) at `C:\Users\seong\anaconda3\envs\Anomalydiffusion\`. Create with `conda create -n Anomalydiffusion python=3.8.5 pip -y`, then install via pip (do NOT use `environment.yaml` — it pulls dead `cudatoolkit=11.3` and conflicting OpenCV variants).
- pip-installed core: `torch==1.12.1+cu113 torchvision==0.13.1+cu113` (extra-index `https://download.pytorch.org/whl/cu113`), `pytorch-lightning==1.5.0`, `omegaconf==2.1.1`, `torchmetrics==0.6.0`, `einops==0.3.0`, `test-tube>=0.7.5`.
- HF stack pinned together: `transformers==4.19.2 huggingface_hub==0.10.1 tokenizers==0.12.1`. Mismatched `huggingface_hub` will crash transformers on import.
- Vision: `kornia==0.6.0 open_clip_torch==2.0.2 timm==0.6.12 invisible-watermark albumentations==1.3.0 imageio==2.9.0 imageio-ffmpeg==0.4.2`.
- **OpenCV: contrib only**, never both. `pip install opencv-contrib-python==4.5.5.64`. If `imgaug` install pulls in `opencv-python` 4.13, immediately `pip uninstall -y opencv-python` then `pip install --no-cache-dir opencv-contrib-python==4.5.5.64` (the uninstall corrupts the shared `cv2/` directory).
- Misc: `safetensors==0.2.7 prettytable==3.6.0 addict==2.4.0 yapf==0.32.0 lpips ninja gdown`.
- `lmdb` needs prebuilt wheel: `pip install --only-binary lmdb lmdb` (source build fails on Windows).
- `basicsr==1.4.2` requires `torchvision==0.13.1` (newer torchvision deletes `transforms.functional_tensor`).
- **`webdataset` is NOT used by the pipeline** — skip it (in `environment.yaml` but unused).
- **Pillow must be <10**: `pip install "pillow<10"` (the codebase uses removed `PIL.Image.LINEAR` alias). Torch's deps install Pillow 10 by default — downgrade *after* torch.
- Undocumented dependencies (not in `environment.yaml` but required at import time): `imgaug`, `taming-transformers-rom1504`, `clip` (install from git: `pip install git+https://github.com/openai/CLIP.git`), `ninja`, `lpips`, `scikit-learn`, `tensorboard`, `gdown`. Install all of these.

### CUDA / MSVC for StyleGAN2 op JIT

`embedding_manager.py` and `embedding_manager2.py` both top-level-import `psp_encoders`, which JIT-compiles two CUDA C++ extensions (`fused_act`, `upfirdn2d`) on first model load via `torch.utils.cpp_extension.load()`. Even `generate_mask.py` (which uses the original `EmbeddingManager`) triggers this — the JIT cannot be avoided.

Required toolchain:
- **VS 2022 Community** with VC C++ workload (`vcvars64.bat` at `C:\Program Files\Microsoft Visual Studio\18\Community\VC\Auxiliary\Build\vcvars64.bat`).
- **CUDA Toolkit 12.8** at `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.8` (cu113 torch with cu128 nvcc works only with `--allow-unsupported-compiler`). The `v11.8` folder on this machine contains *only cuDNN*, not the full toolkit.
- The MSVC version on this machine (cl 14.50 / "VS 18") is *newer* than CUDA 12.8 supports → both op files were patched to pass `extra_cuda_cflags=['--allow-unsupported-compiler']` to `load()`.

**Always launch via the wrapper batch file** so cl + nvcc are both in PATH:

```
C:\Users\seong\AppData\Local\Temp\run_anomaly.bat <script.py> <args...>
```

This wrapper calls `vcvars64.bat`, sets `CUDA_VISIBLE_DEVICES=0`, activates conda, and forwards args to `python`. Direct `conda run -n Anomalydiffusion python ...` will fail at JIT compile because `cl.exe` is not in PATH.

### Required assets and where they live

- **MVTec-AD**: `C:\Datasets-rev002\01.MVTEC_Anomaly_Detection`. The user's directory has 22 entries — only the **15 standard categories** (bottle/cable/capsule/carpet/grid/hazelnut/leather/metal_nut/pill/screw/tile/toothbrush/transistor/wood/zipper) are usable. Variant folders (`capsule_wo_bg_clean`, `capsule-god-30-images*`, `grid-reduce-false-positive-rate`, `leather_original`, `pill_wo_bg`, `transistor-original`) MUST be excluded if running `run-mvtec.py` full sweep.
- **LDM bootstrap (~6 GB)**: the README URL `ommer-lab.com/files/latent-diffusion/nitro/txt2img-f8-large/model.ckpt` returns **404**. Use HF mirror instead: `https://huggingface.co/multimodalart/compvis-latent-diffusion-text2img-large/resolve/main/txt2img-f8-large.ckpt`. There's also an `fp16` variant (3 GB) at the same repo. Place at `anomalydiffusion/models/ldm/text2img-large/model.ckpt`.
- **anomaly-checkpoints**: download from README L64 Drive folder via `gdown --folder ... -O logs/anomaly-checkpoints`. **Then move into a `checkpoints/` subdir** — gdown flattens, but `generate_with_mask.py:118-120` hardcodes `logs/anomaly-checkpoints/checkpoints/{spatial_encoder.pt,embeddings.pt}`.
- **mask-checkpoints**: README L65 Drive folder. The full-folder gdown often fails midway due to abuse-protection on specific subfolders; partial-success is enough if your target subfolder (e.g. `capsule-crack/`) was already fetched. Each subfolder ends up at `logs/mask-checkpoints/<sample>-<anomaly>/checkpoints/embeddings.pt`.
- **U-Net localization ckpts** (15 × ~113 MB): README L66 Drive folder via gdown into `checkpoints/localization/<obj>.pckl`. Downloads cleanly.

### Path-detection bug in U-Net data loader

`unet_utils/data_loader.py` originally had `if 'mvtec' in img_path:` (case-sensitive) to decide whether to use the `_mask.png` suffix. The user's MVTec-AD path contains `MVTEC` (uppercase) which fails the check. **Patched to `'mvtec' in img_path.lower()`**. Don't revert this.

## Pipeline overview

The system is a 4-stage pipeline; each stage is a separate top-level script and they must run in order. Inputs/outputs are coordinated by *implicit* directory conventions, not by argparse — read the script source before reusing paths.

1. **Train anomaly generation model** (`main.py`) — fine-tunes the LDM with a learned spatial encoder + text-embedding tokens (via `ldm/modules/embedding_manager2.py::EmbeddingManager`). Writes embeddings + spatial encoder weights into `logs/<run-name>/checkpoints/`.
2. **Train mask generation model + generate pairs** (`run-mvtec.py`) — orchestrator that iterates every `(category, anomaly_type)` under an MVTec-AD dataset and shells out (`os.system`) to:
   - `train_mask.py` — fine-tunes a per-anomaly mask-generation LDM, saves to `logs/mask-checkpoints/<sample>-<anomaly>/checkpoints/embeddings.pt`.
   - `generate_mask.py` — samples binary masks into `generated_mask/<sample>/<anomaly>/`. Hardcoded to load `logs/mask-checkpoints/<sample>-<anomaly>/checkpoints/embeddings.pt` and the `txt2img-1p4B-finetune.yaml` config.
   - `generate_with_mask.py` — generates anomalous image-mask pairs into `generated_dataset/<sample>/<anomaly>/{image,mask,image-mask,ori,recon}/`. Hardcoded to load `logs/anomaly-checkpoints/checkpoints/{spatial_encoder.pt,embeddings.pt}` and the `txt2img-1p4B-finetune-encoder+embedding.yaml` config.
3. **Train + test the U-Net detector/segmenter** (`train-localization.py` / `test-localization.py`) — DRAEM-style discriminative U-Net (`unet_utils/model_unet.py::DiscriminativeSubNetwork`) trained on `MVTec_Anomaly_Detection` (`unet_utils/data_loader.py`); reports image-level AUROC/AP and pixel-level AUROC/AP/AU-PRO.
4. **Train + test the classifier** (`train-classification.py` / `test-classification.py`) — uses the synthetic image-mask pairs from stage 2.

`cal_ic_lpips.py` evaluates intra-cluster LPIPS diversity for the generated dataset against MVTec-AD originals.

`name-anomaly.txt` is the canonical list of all 73 `category+anomaly_type` combinations the pipeline iterates over (MVTec-AD).

## Common commands

All scripts must run with **CWD = `anomalydiffusion/`** (configs and ckpt paths are loaded relative to CWD). On Windows, always launch via `run_anomaly.bat` (see "CUDA / MSVC for StyleGAN2 op JIT" above) — this `cd`s into the repo, sets up MSVC env, activates conda, and forwards args.

```powershell
# Path uses MVTec-AD at C:\Datasets-rev002\01.MVTEC_Anomaly_Detection on this machine.

# Stage 3 evaluation (verified working, ~1 min/category, all 15)
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat test-localization.py `
    --mvtec_path "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
    --checkpoint_path checkpoints/localization --sample_name all
# Mean AUROC-I = 96.9%, AUROC-P = 97.0%, AU-PRO = 90.2% on RTX 3060 Laptop with bundled ckpts.
# README's "test-localization.py --generated_data_path=$mvtec" is wrong — the actual flag is --mvtec_path.

# Stage 2-b/c single-pair generation (verified working at bs=1/2 with empty_cache)
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat generate_mask.py `
    --data_root "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
    --sample_name capsule --anomaly_name crack
cmd /c C:\Users\seong\AppData\Local\Temp\run_anomaly.bat generate_with_mask.py `
    --data_root "C:\Datasets-rev002\01.MVTEC_Anomaly_Detection" `
    --sample_name capsule --anomaly_name crack
# For texture anomalies (e.g. wood+color), add --adaptive_mask to generate_with_mask.

# Other stages (untested on this machine):
# Stage 1 (anomaly LDM retrain) — NOT RUNNABLE here, needs >>6 GB VRAM. Use the distributed anomaly-checkpoints instead.
# Stage 2 full sweep via run-mvtec.py — uses Linux `os.system('CUDA_VISIBLE_DEVICES=%d python ...')`, not portable to Windows native.
# Stages 3-train, 4 — should work but require generated_dataset/ to be populated first.
```

### VRAM / runtime constraints on RTX 3060 Laptop (6 GB)

The 1.4B-param LDM at fp32 is ~5.5 GB on its own — basically all of VRAM. Inference at the upstream-default `batch_size=8` triggers severe CPU↔GPU swap thrashing (**~35 s per DDIM step** instead of <2 s). Two patches make it usable:

1. **Lower batch size + smaller cnt cap** in `generate_mask.py` (`bs=1`, `cnt>3`) and `generate_with_mask.py` (`bs=2`, `cnt>3`). `bs=1` works for `generate_mask` but causes a tensor-shape error in `generate_with_mask` (the spatial encoder's Conv2d sees `[1, 256, 256, 256]` instead of NCHW) — use `bs≥2` there.
2. **`del images, masks; torch.cuda.empty_cache()`** at the end of each batch loop in both scripts. Without this, allocator fragmentation OOMs on the 2nd batch.

With both patches: `generate_mask` ≈ 3 min/sample (1.78 s/it × 100 ddim steps), `generate_with_mask` ≈ 6 min/sample (3 s/it × 200 ddim steps including the inpainting denoise). Full 73-pair × 500-sample sweep is **not viable on this GPU** — use cloud A100/V100 instead.

To run on a different GPU, restore `bs=8`/`cnt>500` in those scripts. Don't ship the patched values upstream as defaults.

To run a *single* (category, anomaly) instead of the full sweep, invoke `train_mask.py` / `generate_mask.py` / `generate_with_mask.py` directly with `--sample_name=<category> --anomaly_name=<anomaly>`.

## Local patches applied (do not revert)

- **`unet_utils/data_loader.py:60`** — `'mvtec' in img_path` → `'mvtec' in img_path.lower()`. Required for the user's `01.MVTEC_Anomaly_Detection` (uppercase) path.
- **`ldm/models/psp_encoder/stylegan2/op/fused_act.py`** and **`ldm/models/psp_encoder/stylegan2/op/upfirdn2d.py`** — added `extra_cuda_cflags=['--allow-unsupported-compiler']` to `load(...)`. Required for CUDA 12.8 nvcc + MSVC 14.50.
- **`generate_mask.py`** — `batch_size=8` → `1`, `cnt>500` → `cnt>3`, plus `del images, masks; torch.cuda.empty_cache()` after each saved batch. VRAM workaround for 6 GB.
- **`generate_with_mask.py`** — `batch_size=8` → `2`, `cnt>500` → `cnt>3`, plus `del images, imgs, recon_image, ori_images, mask; torch.cuda.empty_cache()` after each saved batch.

## Architectural notes worth knowing before editing

- **Two embedding managers exist**: `ldm/modules/embedding_manager.py` (original Textual Inversion) and `ldm/modules/embedding_manager2.py` (the AnomalyDiffusion variant with spatial encoder + multi-vector tokens). `txt2img-1p4B-finetune-encoder+embedding.yaml` uses `embedding_manager2.EmbeddingManager`; `txt2img-1p4B-finetune.yaml` uses the original. Don't swap them blindly. **Both top-level-import `psp_encoders`**, so even the "original" path triggers the StyleGAN2 op JIT compile.
- **`main.py` and `train_mask.py` are near-duplicates** (~36 KB each, divergent argparse/data wiring). `main.py` trains the anomaly generator (stage 1); `train_mask.py` trains the per-anomaly mask generator (stage 2, called from `run-mvtec.py`). Changes to PyTorch-Lightning glue often need to be mirrored across both.
- **Hardcoded paths in stage-2 scripts**: `generate_mask.py` and `generate_with_mask.py` load checkpoints from `logs/mask-checkpoints/...` and `logs/anomaly-checkpoints/...` respectively, and write outputs to `generated_mask/` / `generated_dataset/` relative to CWD. They take `--data_root` (MVTec path) and `--sample_name` / `--anomaly_name` only — there is no flag to override the checkpoint or output paths.
- **The U-Net detector swaps RGB→BGR** at the input (`gray_batch[:,[2,1,0],:,:]` in `train-localization.py`/`test-localization.py`). Preserve this if you change the data loader, or detection scores will collapse.
- **`run-mvtec.py` skips `test/good`** — it iterates `os.listdir(<category>/test/)` and excludes the `good` subfolder. The MVTec layout is therefore assumed implicitly.
- **Adaptive attention reweighting** (`--adaptive_mask` in `generate_with_mask.py`) is for texture anomalies; structural anomalies use the default. Get this wrong and generation quality drops noticeably.
- **DDPM val step note** (from upstream README): `ldm/models/diffusion/ddpm.py` was patched after the original release to fix a broken validation step; if you re-pull from any older fork, re-apply the fix.

## Tests

There is no test suite. "Test" scripts (`test-localization.py`, `test-classification.py`) are *evaluation* runs that report metrics on MVTec-AD test splits, not unit tests.
