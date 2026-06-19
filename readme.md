# Trellis2 GGUF + Addon Docker Guide

This Trellis2 GGUF stack now includes runtime-managed addon support for:

- SAM3 Segment Anything Model v3
- SegviGen Segment Anything + NeRF Gen
- FaithContouring 
- Pulse MeshAudit
- HyMotion
- UltraShape
- Comfyui-Memory_Cleanup
- ComfyUI-GeometryPack
- ComfyUI-RMBG
- comfyui-AGSoft
- cg-use-everywhere
- ComfyUI-CUP
- comfy_mtb
- ComfyUI_essentials
- ComfyUI-Allor
- ComfyUI-KJNodes
- ComfyUI-Unload-Model
- rgthree-comfy
- was-node-suite-comfyui
- Make-It-Animatable (optional, disabled by default)

The container preflight script installs and validates these addons with environment toggles, while preserving the Trellis2 GGUF baseline pins.

## Requirements

- Docker Desktop with WSL2 backend
- NVIDIA Container Toolkit for Docker
- NVIDIA GPU and driver compatible with CUDA 12.8
- Recommended for this repo baseline: RTX 5080 (Blackwell)

## Quick Start

From Trellis2_Gguf folder:

```bash
docker compose up --build
```

ComfyUI endpoint:

- http://localhost:9188

## What Preflight Now Does

At startup, preflight (`scripts/preflight_launch.py`) performs:

1. Ensures required repos exist:
   - visualbruno/ComfyUI-Trellis2
   - Aero-Ex/ComfyUI-Trellis2-GGUF
2. Ensures addon model directories exist under `/root/ComfyUI/models`.
3. Installs enabled optional addons with per-addon stamps in:
   - `/root/ComfyUI/storage/preflight_stamps`
4. Runs addon readiness checks and targeted repair for:
  - SAM3 (`comfy_env` + `ftfy` + `regex` + `iopath` + `portalocker`)
  - FaithContouring (`torch_scatter` + `atom3d.MeshBVH`)
  - HyMotion (`smplx`)
  - UltraShape (`pytorch_lightning` import chain)
  - RMBG (`rembg`)
5. Ensures SAM3/SegviGen/UltraShape workflow support packs are installed when enabled:
  - Comfyui-Memory_Cleanup
  - ComfyUI-GeometryPack
  - ComfyUI-RMBG
  - comfyui-AGSoft
  - cg-use-everywhere
  - ComfyUI-CUP
  - comfy_mtb
  - ComfyUI_essentials
  - ComfyUI-Allor
  - ComfyUI-KJNodes
  - ComfyUI-Unload-Model
  - rgthree-comfy
  - was-node-suite-comfyui
6. Auto-disables failing optional addons by renaming to `.disabled` when:
  - `COMFYUI_AUTO_DISABLE_FAILED_ADDONS=1` (default)
7. Keeps Trellis2 GGUF runtime deterministic by reasserting `numpy==1.26.4` after addon install pass.
8. Runs GGUF installer once (toggle-controlled).
9. Downloads DINO assets if missing.
10. Runs runtime diagnostics (versions/import checks).
11. Starts ComfyUI.

## Addon Source Map (Upstream)

- SAM3: https://github.com/PozzettiAndrea/ComfyUI-SAM3
- SegviGen: https://github.com/Aero-Ex/ComfyUI-SegviGen
- FaithContouring: https://github.com/krishnancr/ComfyUI-FaithContouring
- Pulse MeshAudit: https://github.com/krishnancr/ComfyUI-Pulse-MeshAudit
- HyMotion main: https://github.com/Aero-Ex/ComfyUI-HyMotion
- HyMotion alt nodes: https://github.com/jtydhr88/ComfyUI-HY-Motion1
- UltraShape: https://github.com/Rizzlord/ComfyUI-UltraShape
- Comfyui-Memory_Cleanup: https://github.com/LAOGOU-666/Comfyui-Memory_Cleanup
- ComfyUI-GeometryPack: https://github.com/PozzettiAndrea/ComfyUI-GeometryPack
- ComfyUI-RMBG: https://github.com/1038lab/ComfyUI-RMBG
- comfyui-AGSoft: https://github.com/Art-xmaster/comfyui-AGSoft
- cg-use-everywhere: https://github.com/chrisgoringe/cg-use-everywhere
- ComfyUI-CUP: https://github.com/AIGODLIKE/ComfyUI-CUP
- comfy_mtb: https://github.com/melMass/comfy_mtb
- ComfyUI_essentials: https://github.com/cubiq/ComfyUI_essentials
- ComfyUI-Allor: https://github.com/Nourepide/ComfyUI-Allor
- ComfyUI-KJNodes: https://github.com/kijai/ComfyUI-KJNodes
- ComfyUI-Unload-Model: https://github.com/SeanScripts/ComfyUI-Unload-Model
- rgthree-comfy: https://github.com/rgthree/rgthree-comfy
- was-node-suite-comfyui: https://github.com/ltdrdata/was-node-suite-comfyui
- Make-It-Animatable (optional): https://github.com/speige/ComfyUI_Make-It-Animatable

## Model Download
- Sam3 - This model can be downloaded from [Hugging Face](https://huggingface.co/facebook/sam3.1), you will need to request access to the model if you don't have it already. Once you have access, download the `model.safetensors`, `config.json`, and `preprocessor_config.json` files and place them in the mapped `facebook` folder on your host (`E:/Files/AI_Models/Trellis2_gguf/models/facebook` by default). Preflight will automatically move them into the correct addon model folder on startup.

## Docker Image Notes

The Docker image now includes Vulkan runtime components required by MeshAudit workflows:

- `libvulkan1`
- `mesa-vulkan-drivers`
- `vulkan-tools`

## Host Path Contract (Compose)

Default compose mappings in this repo:

- `[PATH_TO_MODELS/models/trellis_gguf]` -> `/root/ComfyUI/models/Trellis2`
- `[PATH_TO_MODELS/models/sam3]` -> `/root/ComfyUI/models/sam3`
- `[PATH_TO_MODELS/models/SegviGen]` -> `/root/ComfyUI/models/SegviGen`
- `[PATH_TO_MODELS/models/FaithC]` -> `/root/ComfyUI/models/FaithC`
- `[PATH_TO_MODELS/models/hymotion]` -> `/root/ComfyUI/models/hymotion`
- `[PATH_TO_MODELS/models/ultrashape]` -> `/root/ComfyUI/models/ultrashape`
- `[PATH_TO_MODELS/models/make_it_animatable]` -> `/root/ComfyUI/models/make_it_animatable`
- `[PATH_TO_MODELS/models/text_encoders]` -> `/root/ComfyUI/models/text_encoders`
- `[PATH_TO_MODELS/models/facebook]` -> `/root/ComfyUI/models/facebook`
- `[PATH_TO_MODELS/input]` -> `/root/ComfyUI/input`
- `[PATH_TO_MODELS/output]` -> `/root/ComfyUI/output`
- `[PATH_TO_MODELS/workflows]` -> `/root/ComfyUI/user/default/workflows`

If your host paths differ, update `docker-compose.yml` accordingly.

For `Trellis2LoadMesh` and similar mesh loader nodes, use one of these path styles:

- filename only (example: `Car_Textured_00001_.glb`) when the file is in `/root/ComfyUI/input`
- container absolute path (example: `/root/ComfyUI/output/Car_Textured_00001_.glb`) for files in mounted output
- output subfolder paths must match exact Linux case (for example, `3d` and `3D` are different folders)

Avoid host-only Windows paths like `E:\...` or `C:\...` inside nodes because those paths do not exist inside the Linux container.

## Runtime Toggles

Configured in `docker-compose.yml` environment section.

Core:

- `COMFYUI_ENABLE_BLACKWELL_PATCH=1`
- `COMFYUI_SPARSE_CONV_BACKEND=flex_gemm`
- `COMFYUI_RUN_GGUF_INSTALLER=1`

Global addon controls:

- `COMFYUI_ENABLE_OPTIONAL_ADDONS=1`
- `COMFYUI_AUTO_UPDATE_OPTIONAL_REPOS=0`
- `COMFYUI_FORCE_ADDON_REINSTALL=0`
- `COMFYUI_AUTO_DISABLE_FAILED_ADDONS=1`

Per-addon enable flags:

- `COMFYUI_ADDON_SAM3=1`
- `COMFYUI_ADDON_SEGVIGEN=1`
- `COMFYUI_ADDON_FAITHC=1`
- `COMFYUI_ADDON_PULSE_MESHAUDIT=1`
- `COMFYUI_ADDON_HYMOTION=1`
- `COMFYUI_ADDON_ULTRASHAPE=1`
- `COMFYUI_ADDON_MEMORY_CLEANUP=1`
- `COMFYUI_ADDON_GEOMETRYPACK=1`
- `COMFYUI_ADDON_RMBG=1`
- `COMFYUI_ADDON_AGSOFT=1`
- `COMFYUI_ADDON_CG_USE_EVERYWHERE=1`
- `COMFYUI_ADDON_COMFY_CUP=1`
- `COMFYUI_ADDON_COMFY_MTB=1`
- `COMFYUI_ADDON_ESSENTIALS=1`
- `COMFYUI_ADDON_ALLOR=1`
- `COMFYUI_ADDON_KJNODES=1`
- `COMFYUI_ADDON_UNLOAD_MODEL=1`
- `COMFYUI_ADDON_RGTHREE=1`
- `COMFYUI_ADDON_WAS_SUITE=1`
- `COMFYUI_ADDON_MAKE_IT_ANIMATABLE=0`

## Future Change (Deferred): Option 1

Option 1 is intentionally documented as future work for this stack:

- Migrate the Trellis2 GGUF container runtime from Python 3.10 to Python 3.12.
- Primary goal: improve FaithContouring compatibility by allowing the cp312 `atom3d` wheel path.
- Deferred for now to keep the current cp310 baseline stable while addon and workflow-node reliability improvements are landing.

When you decide to activate this future change, validate end-to-end startup, FaithContouring readiness, and workflow compatibility before making it the default runtime.

Addon install behavior:

- `COMFYUI_RUN_SEGVIGEN_INSTALLER=1`
- `COMFYUI_ALLOW_ADDON_PIN_OVERRIDES=0`
- `COMFYUI_PROTECTED_PINS=torch,torchvision,torchaudio,numpy,transformers,onnxruntime,onnxruntime-gpu,huggingface-hub,huggingface_hub,triton,flash-attn,flash_attn`

### Why protected pins exist

Some addon installers try to force dependency versions (for example `transformers`) that can regress Trellis2 GGUF behavior. Protected pins keep the baseline stable by default. Set `COMFYUI_ALLOW_ADDON_PIN_OVERRIDES=1` only when intentionally debugging addon-specific dependency issues.

## Unified Host Downloader

Use:

- `model_downloader_gui.py`

It now supports:

1. Built-in profiles:
   - Trellis2 GGUF core pack
   - HyMotion model pack
   - UltraShape model
2. Custom URL entries for downloading arbitrary model files to your host model root.

Config is persisted in:

- `downloader_config.json`

### Custom URL format

One line per file:

```text
https://example.com/model.bin
https://example.com/model.bin | custom/path/model.bin
https://example.com/model.bin | custom/path/model.bin | Friendly Label
```

For Hugging Face `.../resolve/main/...` URLs, the downloader auto-derives the relative path if omitted.

## Workflows in This Repo Using Addons

- `workflows/PixelArtistry_Sam3_Segmentation.json` (SAM3 + SegviGen + utility packs)
- `workflows/SegvGen_Textured_Mesh.json` (SAM3 + SegviGen)
- `workflows/Trellis2FaithC_Modular.json` (FaithC + Pulse)
- `workflows/Trellis2FaithC_Modular_MV.json` (FaithC + Pulse + MV)
- `workflows/PixelArtistry_Trellis2_UltraShape03.json` (UltraShape + GeometryPack + Memory Cleanup + RMBG)

## custom_nodes Mount Behavior

Compose mounts `./custom_nodes` into container:

- Host: `./custom_nodes`
- Container: `/root/ComfyUI/custom_nodes`

Implications:

- If host folder is empty, preflight clones required/enabled repos.
- If host folder already has repos, preflight reuses them.
- Preflight install stamps are under `/root/ComfyUI/storage/preflight_stamps`.

## Troubleshooting

### 1) Missing addon nodes in ComfyUI

- Verify addon enable flags in `docker-compose.yml`.
- Check container logs for clone/install output from preflight.
- Ensure host `custom_nodes` mount is writable and not corrupted.

### 2) Model not found errors

- Verify host model files exist in mapped folders.
- Confirm target path in compose matches node expectations.
- For Trellis2 GGUF core, `pipeline.json` must exist in the mapped `trellis_gguf` root.

### 3) FaithC warnings (`torch_scatter` / `atom3d`)

Preflight now attempts deterministic FaithContouring dependency setup:

- Installs `torch-scatter` from `data.pyg.org` wheel index for the active Torch/CUDA pair.
- Installs a local FaithC Linux `atom3d` wheel when ABI-compatible.
- Falls back to PyPI only when no compatible local wheel is available.

If readiness checks still fail, the addon is auto-disabled (default behavior) and a clear warning is logged.

### 4) UltraShape import failures (for example `lightning_utilities` missing)

UltraShape now installs from upstream `UltraShape-1.0/requirements.txt` with protected-pin filtering.
If `pytorch_lightning`, `lightning_utilities`, or UltraShape import-chain checks fail, preflight auto-disables the addon by default and logs the reason.

### 4b) GeometryPack import failure (`ModuleNotFoundError: comfy_dynamic_widgets`)

If startup logs show GeometryPack loading followed by:

- `ModuleNotFoundError: No module named 'comfy_dynamic_widgets'`

run one forced addon reinstall cycle:

- Set `COMFYUI_FORCE_ADDON_REINSTALL=1`
- Recreate/start the container
- Confirm preflight logs show `addon readiness OK: ComfyUI-GeometryPack`
- Set `COMFYUI_FORCE_ADDON_REINSTALL=0` after the recovery startup

Preflight now validates GeometryPack readiness against both `comfy_env` and `comfy_dynamic_widgets` so partial installs are detected and repaired before ComfyUI node import.

### 4c) GeometryPack MeshFix failure (`ImportError: pymeshfix is required`)

If UltraShape/GeometryPack runs fail with:

- `ImportError: pymeshfix is required. Install with: pip install pymeshfix`

run one forced addon reinstall cycle:

- Set `COMFYUI_FORCE_ADDON_REINSTALL=1`
- Recreate/start the container
- Confirm logs show `addon readiness OK: ComfyUI-GeometryPack`
- Confirm logs no longer show `ImportError: pymeshfix is required`
- Set `COMFYUI_FORCE_ADDON_REINSTALL=0` after successful recovery startup

Preflight now validates GeometryPack readiness against `comfy_env`, `comfy_dynamic_widgets`, and `pymeshfix`, so missing MeshFix dependencies are repaired before workflow execution.

### 4d) SAM3 tokenizer import failure (`ModuleNotFoundError: ftfy`)

If startup or execution logs show:

- `ModuleNotFoundError: No module named 'ftfy'`

run one forced addon reinstall cycle:

- Set `COMFYUI_FORCE_ADDON_REINSTALL=1`
- Recreate/start the container
- Confirm preflight logs show `addon readiness OK: ComfyUI-SAM3`
- Set `COMFYUI_FORCE_ADDON_REINSTALL=0` after the recovery startup

You can also validate imports directly in the running container:

```bash
docker exec comfyui_trellis2_gguf python3 -c "import comfy_env, ftfy, regex, iopath, portalocker; print('sam3 deps ok')"
```

Preflight now validates SAM3 readiness against `comfy_env`, `ftfy`, `regex`, `iopath`, and `portalocker`, so missing tokenizer dependencies are repaired before workflow execution.

### 4e) SegviGen Scene conversion failure (`AttributeError: 'Scene' object has no attribute 'to_mesh'`)

If execution logs show:

- `AttributeError: 'Scene' object has no attribute 'to_mesh'`

the SegviGen conversion helper is using a trimesh API that is unavailable in the pinned runtime (`trimesh==4.10.1`).

Recovery steps:

- Ensure your workspace has the updated `custom_nodes/ComfyUI-SegviGen/inference_full.py` from this repo version.
- Recreate/start the container so the mounted node code reloads.
- Re-run the workflow; SegviGen now converts `Scene` assets by collecting scene geometries and merging them into a single mesh before voxelization.

### 5) SAM3/SegviGen workflow missing node packs (`Unknown pack` or missing custom packs)

These packs are now managed by preflight when enabled:

- `COMFYUI_ADDON_MEMORY_CLEANUP=1`
- `COMFYUI_ADDON_GEOMETRYPACK=1`
- `COMFYUI_ADDON_RMBG=1`
- `COMFYUI_ADDON_AGSOFT=1`
- `COMFYUI_ADDON_CG_USE_EVERYWHERE=1`
- `COMFYUI_ADDON_COMFY_CUP=1`
- `COMFYUI_ADDON_COMFY_MTB=1`
- `COMFYUI_ADDON_ESSENTIALS=1`
- `COMFYUI_ADDON_ALLOR=1`
- `COMFYUI_ADDON_KJNODES=1`
- `COMFYUI_ADDON_UNLOAD_MODEL=1`
- `COMFYUI_ADDON_RGTHREE=1`
- `COMFYUI_ADDON_WAS_SUITE=1`

If a workflow still shows missing packs:

- Set `COMFYUI_FORCE_ADDON_REINSTALL=1` for one startup.
- Recreate the container.
- Confirm clone/install logs for the enabled addon set, then set force reinstall back to `0`.
- If ComfyUI still reports `Unknown pack (1)`, keep startup non-blocking and verify node registration after the addon reinstall pass completes.

### 6) SegviGen dependency conflicts

If SegviGen requires packages that conflict with Trellis baseline:

- Keep `COMFYUI_ALLOW_ADDON_PIN_OVERRIDES=0` for stable default.
- If needed for testing, set `COMFYUI_ALLOW_ADDON_PIN_OVERRIDES=1`, rebuild/restart, and validate workflows.

### 7) Pulse MeshAudit runtime issues

- Ensure Vulkan runtime is present (included in Dockerfile).
- If still failing, run inside container:

```bash
docker exec comfyui_trellis2_gguf vulkaninfo
```

### 8) Make-It-Animatable caveats

This addon is intentionally disabled by default in this stack (`COMFYUI_ADDON_MAKE_IT_ANIMATABLE=0`). Enable only when you specifically need it and expect additional setup/debugging.

### 9) Force reinstall addons after changing toggles/repo contents

Set:

- `COMFYUI_FORCE_ADDON_REINSTALL=1`

Start once, then set back to `0`.

## Useful Commands

Rebuild image:

```bash
docker compose build --no-cache
```

Restart stack:

```bash
docker compose up -d
```

Tail logs:

```bash
docker logs -f comfyui_trellis2_gguf
```

## References

Core:

- https://github.com/visualbruno/ComfyUI-Trellis2
- https://github.com/Aero-Ex/ComfyUI-Trellis2-GGUF
- https://huggingface.co/Aero-Ex/Trellis2-GGUF

Requested addons:

- https://github.com/PozzettiAndrea/ComfyUI-SAM3
- https://github.com/Aero-Ex/ComfyUI-SegviGen
- https://github.com/krishnancr/ComfyUI-FaithContouring
- https://github.com/krishnancr/ComfyUI-Pulse-MeshAudit
- https://github.com/Aero-Ex/ComfyUI-HyMotion
- https://github.com/jtydhr88/ComfyUI-HY-Motion1
- https://github.com/Rizzlord/ComfyUI-UltraShape
- https://github.com/Art-xmaster/comfyui-AGSoft
- https://github.com/chrisgoringe/cg-use-everywhere
- https://github.com/AIGODLIKE/ComfyUI-CUP
- https://github.com/melMass/comfy_mtb
- https://github.com/cubiq/ComfyUI_essentials
- https://github.com/Nourepide/ComfyUI-Allor
- https://github.com/kijai/ComfyUI-KJNodes
- https://github.com/SeanScripts/ComfyUI-Unload-Model
- https://github.com/rgthree/rgthree-comfy
- https://github.com/ltdrdata/was-node-suite-comfyui
- https://huggingface.co/infinith/UltraShape
- https://huggingface.co/SumitMathur8956/Hy-Motion1.0
- https://huggingface.co/Aero-Ex/Hy-Motion1.0
- https://github.com/speige/ComfyUI_Make-It-Animatable
# Trellis2 GGUF + ComfyUI Docker Guide

This setup runs Trellis2 GGUF fully inside Docker and does not require running the Windows BAT installers.

## Requirements

- Docker Desktop (WSL2 backend)
- NVIDIA Container Toolkit configured for Docker
- NVIDIA driver with CUDA 12.8 runtime compatibility
- GPU: RTX 5080 (Blackwell, compute capability 12.0)

## What This Docker Setup Handles

At startup, the container preflight now does the following:

1. Ensures required custom node repos exist:
   - visualbruno/ComfyUI-Trellis2
   - Aero-Ex/ComfyUI-Trellis2-GGUF
2. Runs the GGUF installer script once per container when enabled.
3. Downloads DINOv3 files if missing:
   - model.safetensors
   - config.json
   - preprocessor_config.json
4. Logs Python, Torch, CUDA, NumPy, and Hugging Face Hub versions.
5. Applies Blackwell patch logic when available on compute capability 10.0+ GPUs.
6. Performs runtime import checks for:
   - flash_attn
   - cumesh
   - nvdiffrast
   - nvdiffrec_render
   - flex_gemm
   - o_voxel

Image build now also includes:

- ComfyUI-Manager (Manager button in UI)
- onnxruntime-gpu (required by rembg background-removal paths)

## Model Download Workflow (Host-Side)

Keep using your existing host downloader app and map the folder into Docker.

- Preferred downloader in this repo:
  - model_downloader_gui.py
- Target model folder on host:
  - [PATH_TO_MODELS/models/trellis_gguf]

Expected layout:

```
trellis_gguf/
|- pipeline.json
|- refiner/
|- shape/
|- texture/
|- decoders/
|  |- Stage1/
|  |- Stage2/
|- encoders/
```

## Docker Compose Volumes

The compose file maps:

- Trellis model folder:
  - [PATH_TO_MODELS/models/trellis_gguf] -> /root/ComfyUI/models/Trellis2
- Input folder:
  - [PATH_TO_MODELS/input] -> /root/ComfyUI/input
- Output folder:
  - [PATH_TO_MODELS/output] -> /root/ComfyUI/output
- Facebook DINO folder:
  - [PATH_TO_MODELS/models/facebook] -> /root/ComfyUI/models/facebook

If the DINO files are not present in the facebook folder, preflight downloads them automatically.

## Build and Run

From the Trellis2_Gguf folder:

```bash
docker compose up --build
```

UI endpoint:

- http://localhost:9188

## Workflows Included

- workflows/High_Quality_GGUF.json
- workflows/Trellis2Multiviews_GGUF.json

Both workflows expect Trellis2LoadModel_GGUF with TRELLIS.2-4B and GGUF Q4_K_M.

## Runtime Environment Toggles

You can control preflight behavior with compose environment variables:

- COMFYUI_ENABLE_BLACKWELL_PATCH=1
  - 1: attempt Blackwell patch when compute capability >= 10.0
  - 0: disable patch attempt
- COMFYUI_SPARSE_CONV_BACKEND=flex_gemm
  - Default/recommended for GGUF on RTX 5080 in this setup
  - Supported values: none, spconv, torchsparse, flex_gemm
  - This override is applied after Blackwell patch logic
- COMFYUI_RUN_GGUF_INSTALLER=1
  - 1: run GGUF installer once per container
  - 0: skip installer pass
- COMFYUI_EXTRA_ARGS
  - optional extra ComfyUI CLI args

## Blender UV Unwrap Support (bpy)

This image now attempts a best-effort install of `bpy` during build so
`uv_unwrap_method = Blender` can run when compatible wheels are available.

On the current Docker baseline in this repo (Ubuntu 22.04 + Python 3.10),
`pip` may report no available `bpy` wheels. In that case, fallback to
`Xatlas` is expected behavior.

- If `bpy` and `bmesh` import successfully, Blender unwrap is available.
- If they are unavailable for the current Python/runtime combination,
  startup continues and Trellis2 falls back to `Xatlas` automatically.

Preflight logs now include an explicit status line for Blender unwrap support.

### Verify bpy in container

```bash
docker exec comfyui_trellis2_gguf python3 -c "import bpy, bmesh; print('bpy ok')"
docker exec comfyui_trellis2_gguf python3 -c "import sys; sys.path.insert(0, '/root/ComfyUI/custom_nodes/ComfyUI-Trellis2-GGUF'); from trellis2_gguf.utils.unwrap_utils import check_bpy_available; print(check_bpy_available())"
```

## Notes About custom_nodes Mount

Compose maps ./custom_nodes into /root/ComfyUI/custom_nodes.
Compose also maps ./scripts/preflight_launch.py directly into /root/ComfyUI/scripts/preflight_launch.py.

- If your host custom_nodes folder is empty, preflight will clone required Trellis repos at startup.
- If your host custom_nodes folder already contains those repos, they are reused.
- Launcher edits in Trellis2_Gguf/scripts/preflight_launch.py now apply on restart/recreate without rebuilding the image.

## Troubleshooting

### Missing Trellis2LoadModel_GGUF node

- Check container logs for preflight clone/install output.
- Ensure custom node paths exist under /root/ComfyUI/custom_nodes.

### Missing model files in workflow

- Verify host folder [PATH_TO_MODELS/models/trellis_gguf] contains pipeline.json at root.
- Verify compose mount path is unchanged.

### Missing DINO model

- Check facebook mount path maps to /root/ComfyUI/models/facebook.
- Preflight downloads DINO files automatically if missing.

### CUDA extension import warnings

The Dockerfile now attempts multiple install paths (wheel and fallback/source). If a package is unavailable for the exact environment, startup continues with warnings and some workflow steps may degrade.

### ModuleNotFoundError: No module named 'spconv'

- Cause: backend got set to spconv but spconv is not installed in this container stack.
- Recommended fix: keep COMFYUI_SPARSE_CONV_BACKEND=flex_gemm.
- If you intentionally need spconv, install a compatible spconv build and then set COMFYUI_SPARSE_CONV_BACKEND=spconv.
- On startup, preflight now logs the effective sparse backend and warns if spconv is selected but unavailable.

### NameError: name 'out_faces_int32' is not defined

- Cause: a duplicated unwrap+rasterization path in ComfyUI-Trellis2-GGUF referenced `out_faces_int32` before defining it.
- Fix in this repo: `nodes.py` now converts `out_faces` to int32 before rasterization and validates face tensor shape.
- If this reappears after updating custom nodes, re-apply this repo version of `custom_nodes/ComfyUI-Trellis2-GGUF/nodes.py` and restart the service.

### ModuleNotFoundError: No module named 'onnxruntime'

- Cause: rembg import path requires onnxruntime provider packages.
- Fix in this repo: image installs `onnxruntime-gpu` and reasserts it after custom-node installs.
- If this reappears after major dependency changes, rebuild image with `docker compose build --no-cache` and recreate the service.

### Blackwell-specific issues

- Keep CUDA 12.8 and Torch 2.8.0+cu128 alignment.
- Keep COMFYUI_ENABLE_BLACKWELL_PATCH=1 for RTX 5080.

## References

- https://github.com/visualbruno/ComfyUI-Trellis2
- https://github.com/Aero-Ex/ComfyUI-Trellis2-GGUF
- https://huggingface.co/Aero-Ex/Trellis2-GGUF
