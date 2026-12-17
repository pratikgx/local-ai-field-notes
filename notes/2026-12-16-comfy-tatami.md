# 2026-12-16: Comfy Tatami on my 64GB M5 Pro Mac mini

Comfy Tatami (Comfy-Org/Comfy-Tatami, Apache-2.0) turns one flat texture into five PBR maps: base color, normal, height, roughness and ambient occlusion. It is five LoRAs fine-tuned from Marigold v2 on Qwen-Image-Edit-2509.

## Setup

- Machine: Apple M5 Pro Mac mini, 64 GB unified memory, macOS 27.2.1, AC power.
- ComfyUI 0.49.0 (the official image-to-material template uses the Seamless Tiling nodes added in 0.49.0; the older 0.44.0 copy on this Mac does not have them).
- PyTorch 2.15.0, Python 3.12.15, comfy-kitchen 0.2.44, ComfyUI-MPS-INT8 custom node 0.1.0 (for the int8 base on Apple Silicon).
- Base model: qwen_image_edit_2509_int8_convrot.safetensors (20.5 GB), Comfy's int8 ConvRot quantization of Qwen-Image-Edit-2509. 840 linear weights stored as int8 with per-row scales, 247 weights kept in bf16. Unchanged from the repo.
- Int8 caveat: the MPS-INT8 add-on registered, but its "first int8 kernel call" message never appeared in the logs, and ComfyUI lists int8_tensorwise under emulated ops on this device. The weights are the int8 files, but the int8 kernel may have been emulated (weights unpacked to higher precision for the math) rather than run natively. I could not confirm which path ran.
- Workflow: official template "Comfy Tatami: Image to PBR Material" (image_tatami_i2mat.json), converted to API format. Euler, sigmas "0.5, 0" (1 step), DisableNoise, shift 1.73 img_to_img_velocity, seamless tiling on (template default).
- Server: `python main.py --listen 127.0.0.1 --port 8199 --cache-none` (cache off so every run recomputes).
- A background app was paused at my request during the session.
- Inputs: the stratified sandstone and roman brick wall example textures, cropped from the model card's showcase images (541x541 crops) and resized to 1024x1024 and 2048x2048 with Lanczos. They are not the original template input files.
- Protocol: same input, deterministic workflow (no noise), 1 warmup + 3 timed runs, median reported. Per-map times come from the server's node execution events.

## Results (medians)

| Test | All 5 maps, one run | Base color | Normal | Height | Roughness | AO | Peak memory |
|---|---|---|---|---|---|---|---|
| 1024 px, stratified sandstone | 137.8 s | 26.09 s | 26.53 s | 25.90 s | 25.91 s | 26.21 s | 28.55 GiB (30.7 GB) |
| 1024 px, roman brick wall | 135.62 s | | | | | | 28.06 GiB |
| 2048 px, tiled VAE, stratified sandstone | 347.34 s | 69.06 s | 68.97 s | 68.36 s | 68.58 s | 68.67 s | 27.15 GiB (29.2 GB) |
| 2048 px, tiled VAE, roman brick wall (1 run) | 335.83 s | | | | | | 27.15 GiB |

Per-map columns are standalone single-map runs. First run of each session: 136.94 s at 1024 px, 336.51 s at 2048 px.

## 2048 px (tiled VAE caveat)

The official workflow fails at 2048 px on this Mac during VAE encode with "MPSGraph does not support tensor dims larger than INT_MAX" (VAE attention). Turning seamless tiling off and enabling PyTorch's MPS CPU fallback did not help. Replacing the three VAEEncode and five VAEDecode nodes with VAEEncodeTiled and VAEDecodeTiled (tile 512, overlap 64) made 2048 px work. Caveat: the 2048 px runs use tiled VAE encode and decode instead of the standard VAE nodes in the official workflow. Tiled VAE can change seams and fine detail, so the 2048 px numbers are not the same pipeline as 1024 px and should not be compared with 1024 px as if only the resolution changed.

## Lab reference

Comfy's blog says the end-to-end text-to-material workflow runs in 130 seconds on an RTX Spark, with each image generation taking about 20 seconds. That includes generating the texture from text, so it is not directly comparable to these texture-to-maps timings, and it is a different machine.

## Charts

![Seconds per map](img/2026-12-16-comfy-tatami-seconds_per_map.png)

![Full run breakdown](img/2026-12-16-comfy-tatami-full_run_breakdown.png)

![Peak memory](img/2026-12-16-comfy-tatami-peak_memory.png)

## Links

- Dataset (data, scripts, charts, outputs): https://huggingface.co/datasets/pratikgx/comfy-tatami-m5-pro-mac-mini-bench
- Original model: https://huggingface.co/Comfy-Org/Comfy-Tatami
- Comfy blog: https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material
