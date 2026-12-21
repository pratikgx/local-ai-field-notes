# 2026-12-16: Apple FLiTo image-to-3D on my 64GB M5 Pro Mac mini

Apple released FLiTo, a fast image-to-3D model that turns one image into a 3D Gaussian splat. I ran the official ml-flito demo on my Mac mini with all three released generators: 1-step, 4-step DMD init and 4-step MF init.

## Setup

- Machine: Apple M5 Pro Mac mini, 64 GB unified memory, macOS 27.2.1, AC power.
- Code: apple-aiml-research/ml-flito, commit cbdd990, with pixi 0.82.0, torch 2.9.1 and mlx 0.31.2. The generator ran on the Apple GPU through PyTorch MPS.
- Checkpoints: flito_1step.ckpt (4.06 GB), flito_4step_dmdinit.ckpt (3.61 GB), flito_4step_mfinit.ckpt (4.06 GB), from apple/FLiTo, unchanged, demo default precision.
- Settings: each checkpoint's defaults (1-step meanflow 1 step, 4-step DMD init flow matching 4 steps, 4-step MF init meanflow 4 steps; Euler, CFG 1.0).
- A background app was paused at my request during the session.
- Inputs: the demo's three example images (castle, phonograph, mailbox).
- Protocol: per image, 1 discarded warmup and 3 timed runs. Generation time is the demo's sampling plus decoding time, without background removal and PLY saving. Medians cover 9 timed runs per variant.

## Results (medians)

| Generator | SDF mesh tools | Median generation | Sampling | Decoding | Peak whole-Mac memory used |
|---|---|---|---|---|---|
| 1-step (first pass) | on | 6.439 s | 4.918 s | 1.565 s | not recorded |
| 1-step (second pass) | on | 6.457 s | 4.964 s | 1.469 s | 61.10 GB |
| 1-step | off | 6.313 s | 4.882 s | 1.422 s | 44.10 GB |
| 4-step DMD init | on | 17.484 s | 15.648 s | 1.846 s | 65.37 GB |
| 4-step DMD init | off | 16.598 s | 15.226 s | 1.374 s | 42.93 GB |
| 4-step MF init | on | 20.494 s | 19.101 s | 1.399 s | 58.97 GB |

The 1-step generator is about 2.7x faster than 4-step DMD init and about 3.2x faster than 4-step MF init. Most of the time is sampling; decoding stays around 1.4 to 1.8 s. Output PLY files are 151 to 186 MB.

## Caveats

- The 4-step DMD init run with the demo default peaked at 65.37 GB of whole-Mac memory used, above 64 GB in decimal units. 64 GiB is 68.7 GB and the sampler counts compressed memory, so the Mac did not run out of RAM, but memory use was heavy. With `--sdf_mesh off` it peaked at 42.93 GB.
- The preview sheets are simple point previews of the PLY files, not full splat renders. The castle preview looks rough, while the mailbox and phonograph previews look close to their inputs.
- Apple's model card lists 3.2 s for 1-step on an M5 Max MacBook over 50 Objaverse objects, a different chip and input set, so it is not directly comparable.

## Charts

![Seconds per object](img/2026-12-16-apple-flito-seconds_dots.png)

![Sampling and decoding](img/2026-12-16-apple-flito-sampling_decoding.png)

![Peak memory](img/2026-12-16-apple-flito-peak_memory.png)

## Previews

![Mailbox](img/2026-12-16-apple-flito-mailbox_preview.png)

![Phonograph](img/2026-12-16-apple-flito-phonograph_preview.png)

## Links

- Dataset (data, raw runs, logs, scripts, charts, previews): https://huggingface.co/datasets/pratikgx/apple-flito-m5-pro-mac-mini-bench
- Model: https://huggingface.co/apple/FLiTo
- Code: https://github.com/apple-aiml-research/ml-flito

Credit to Apple Machine Learning Research for FLiTo. Measurements: CC BY 4.0, attribution Pratik Gandhi.
