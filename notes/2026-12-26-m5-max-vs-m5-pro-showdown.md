# 2026-12-26: M5 Max (128GB) vs M5 Pro Mac mini (64GB) local AI showdown

**Headline:** Doubling GPU cores and memory bandwidth did not make every model 2x faster. On the dense Muse-Glimmer-1.5-30B MLX 4-bit at 512 context, my 128GB M5 Max MacBook Pro generated 34.98 tok/s vs 14.97 tok/s on my 64GB M5 Pro Mac mini (2.34x) and read the prompt at 728.36 vs 300.38 tok/s (2.42x). On the sparse MoE Qwen4-35B-A3B MLX 4-bit, prompt processing was 1.72x to 1.96x faster, but generation was only 1.13x to 1.20x faster (84.01 vs 69.76 tok/s at 512).

The M5 Max has 40 GPU cores and 614 GB/s memory bandwidth; the M5 Pro Mac mini has 20 GPU cores and 307 GB/s. Same models, same MLX builds, same prompts and same MLX runtimes on both Macs. The M5 Max runs are from 2026-12-25 and 2026-12-26. The Mac mini baselines are from 2026-12-03 (Qwen4) and 2026-12-18 (Muse-Glimmer).

## Setup

- M5 Max: MacBook Pro (Mac17,11), Apple M5 Max, 40 GPU cores, 128GB unified memory, 614 GB/s, macOS 27.3.1, on battery
- M5 Pro: Mac mini, Apple M5 Pro, 20 GPU cores, 64GB unified memory, 307 GB/s, macOS 27.2.1, on AC power. A background app was paused at the owner's request during the baseline runs.
- Qwen4-35B-A3B MLX 4-bit: [mlx-community/Qwen4-35B-A3B-4bit-text](https://huggingface.co/mlx-community/Qwen4-35B-A3B-4bit-text), mlx 0.32.5 + mlx-lm 0.32.3.dev27+g7b35ab571 (draft PR #2140), thinking off
- Muse-Glimmer-1.5-30B MLX 4-bit: [Shiftedx/Muse-Glimmer-1.5-30B-QAD-INT4-Vision-MLX](https://huggingface.co/Shiftedx/Muse-Glimmer-1.5-30B-QAD-INT4-Vision-MLX), mlx 0.32.4 + mlx-lm 0.32.2, reasoning_effort=low
- Muse-Glimmer-1.5-30B MLX 8-bit: [merge-pt/Muse-Glimmer-1.5-30B-oQ8e](https://huggingface.co/merge-pt/Muse-Glimmer-1.5-30B-oQ8e), mlx 0.32.4 + mlx-lm 0.32.2, reasoning_effort=low
- Temperature 0, 256 generated tokens, 1 discarded warmup, then 3 timed runs at 512, 4K, 16K and 32K, 2 at 64K and 1 at 128K. Median reported. Speed only.

## Results

| Model / build | Context | Prompt tok/s M5 Max | Prompt tok/s M5 Pro | Prompt x | Gen tok/s M5 Max | Gen tok/s M5 Pro | Gen x | TTFT s M5 Max | TTFT s M5 Pro | Peak MLX GB M5 Max | Peak MLX GB M5 Pro | Eff. BW GB/s M5 Max (% of 614) | Eff. BW GB/s M5 Pro (% of 307) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen4-35B-A3B MLX 4-bit (mlx-4bit-gs64) | 512 | 2812.39 | 1603 | 1.75 | 84.01 | 69.76 | 1.2 | 0.183 | 0.321 | 32.31 | 32.3 | 160.7 (26.2%) | 133.41 (43.5%) |
| Qwen4-35B-A3B MLX 4-bit (mlx-4bit-gs64) | 4K | 4050.96 | 2070.8 | 1.96 | 75.04 | 63.7 | 1.18 | 1.015 | 1.982 | 33.42 | 33.42 | 149 (24.3%) | 126.51 (41.2%) |
| Qwen4-35B-A3B MLX 4-bit (mlx-4bit-gs64) | 16K | 3513.2 | 1910.4 | 1.84 | 71.29 | 62.84 | 1.13 | 4.679 | 8.589 | 33.88 | 33.88 | 159.5 (26%) | 140.6 (45.8%) |
| Qwen4-35B-A3B MLX 4-bit (mlx-4bit-gs64) | 32K | 3270.8 | 1901.8 | 1.72 | 70.07 | 61.81 | 1.13 | 10.048 | 17.255 | 34.53 | 34.53 | 180.3 (29.4%) | 159.04 (51.8%) |
| Muse-Glimmer-1.5-30B MLX 4-bit (Meta QAD INT4 repack) | 512 | 728.36 | 300.38 | 2.42 | 34.98 | 14.97 | 2.34 | 0.8576 | 2.0786 | 15.45 | 16.005 | 493.87 (80.4%) | 211.35 (68.8%) |
| Muse-Glimmer-1.5-30B MLX 4-bit (Meta QAD INT4 repack) | 4K | 674.7 | 295.43 | 2.28 | 31.56 | 14.6 | 2.16 | 6.2142 | 14.1907 | 15.724 | 16.699 | 448.88 (73.1%) | 207.66 (67.6%) |
| Muse-Glimmer-1.5-30B MLX 4-bit (Meta QAD INT4 repack) | 16K | 553.14 | 285.36 | 1.94 | 23.61 | 14.56 | 1.62 | 29.8095 | 57.7823 | 15.885 | 17.009 | 339.67 (55.3%) | 209.47 (68.2%) |
| Muse-Glimmer-1.5-30B MLX 4-bit (Meta QAD INT4 repack) | 32K | 543.64 | 277.49 | 1.96 | 21.96 | 14.09 | 1.56 | 60.4609 | 118.4517 | 16.103 | 17.446 | 320.72 (52.2%) | 205.78 (67%) |
| Muse-Glimmer-1.5-30B MLX 4-bit (Meta QAD INT4 repack) | 64K | 462.93 | 259.77 | 1.78 | 21.07 | 13.25 | 1.59 | 142.0435 | 252.6929 | 16.539 | 18.318 | 316.915 (51.6%) | 199.29 (64.9%) |
| Muse-Glimmer-1.5-30B MLX 4-bit (Meta QAD INT4 repack) | 128K | 561.46 | 231.07 | 2.43 | 21.05 | 12.07 | 1.74 | 233.6517 | 567.737 | 17.421 | 20.07 | 334.98 (54.6%) | 192.08 (62.6%) |
| Muse-Glimmer-1.5-30B MLX 8-bit (oQ8e, mixed ~8.98 bpw) | 512 | 744.71 | 359 | 2.07 | 17.87 | 9.83 | 1.82 | 0.8388 | 1.7392 | 29.99 | 29.99 | 503.96 (82.1%) | 277.22 (90.3%) |
| Muse-Glimmer-1.5-30B MLX 8-bit (oQ8e, mixed ~8.98 bpw) | 4K | 627.18 | 397.97 | 1.58 | 17.12 | 9.77 | 1.75 | 6.6962 | 10.5521 | 30.524 | 30.524 | 484.59 (78.9%) | 276.55 (90.1%) |
| Muse-Glimmer-1.5-30B MLX 8-bit (oQ8e, mixed ~8.98 bpw) | 16K | 654.98 | 398.12 | 1.65 | 17.04 | 9.62 | 1.77 | 25.1748 | 41.4166 | 30.684 | 30.684 | 485.12 (79%) | 273.87 (89.2%) |
| Muse-Glimmer-1.5-30B MLX 8-bit (oQ8e, mixed ~8.98 bpw) | 32K | 552.56 | 384.35 | 1.44 | 15.2 | 9.34 | 1.63 | 59.4825 | 85.5129 | 30.903 | 30.903 | 436.05 (71%) | 267.94 (87.3%) |
| Muse-Glimmer-1.5-30B MLX 8-bit (oQ8e, mixed ~8.98 bpw) | 64K | 530.16 | 366.885 | 1.45 | 14.03 | 9.135 | 1.54 | 123.8179 | 178.9169 | 31.339 | 31.339 | 408.605 (66.5%) | 266.045 (86.7%) |
| Muse-Glimmer-1.5-30B MLX 8-bit (oQ8e, mixed ~8.98 bpw) | 128K | 392.35 | 333.39 | 1.18 | 9.89 | 8.61 | 1.15 | 334.3628 | 393.4919 | 32.212 | 32.221 | 296.66 (48.3%) | 258.27 (84.1%) |

Effective bandwidth is a model-geometry estimate, not a hardware counter.

## What the numbers say

- Dense Muse-Glimmer reads nearly all of its weights for every generated token, so it uses most of the available memory bandwidth: an estimated 80.4% of 614 GB/s for MLX 4-bit and 82.1% for MLX 8-bit at 512 context on the M5 Max. That is why it gets close to 2x, and above 2x, at short context.
- Sparse Qwen4-35B-A3B activates only about 3B parameters per token, so generation reads far fewer bytes: an estimated 26.2% of 614 GB/s at 512 context on the M5 Max. Generation gains little from the extra bandwidth, while prompt processing, which is compute-heavy, gains 1.7x to 2.0x.
- As context grows, the dense model's generation speedup shrinks: Muse 4-bit goes from 2.34x at 512 to 1.74x at 128K, and Muse 8-bit from 1.82x at 512 to 1.54x at 64K.

## Caveats

- The M5 Max ran on battery, while the Mac mini baselines ran on AC power.
- macOS versions differ: 27.3.1 on the M5 Max vs 27.2.1 on the Mac mini.
- Muse-Glimmer 8-bit at 128K (9.89 vs 8.61 tok/s, 1.15x) ran as the M5 Max battery reached 3 to 5% before it was plugged in, so treat that point as unreliable. It is left out of headline claims.
- The Muse-Glimmer 4-bit session on the M5 Max had long wall-clock gaps between the 64K runs and before the 128K run, because the MacBook slept on battery during the session.
- Speed only. No quality or needle tests were run on the M5 Max, and energy use was not measured.

## Charts

![Speed at 512 context](img/2026-12-26-m5-max-vs-m5-pro-chart1_512_bars.png)

![Speedup of M5 Max over M5 Pro by context](img/2026-12-26-m5-max-vs-m5-pro-chart2_speedup.png)

![Generation speed as context grows](img/2026-12-26-m5-max-vs-m5-pro-chart3_context_scaling.png)

## Links

- Dataset (comparison table, M5 Max raw outputs, logs, scripts, charts): https://huggingface.co/datasets/pratikgx/m5-max-vs-m5-pro-local-ai-showdown
- Mac mini Muse-Glimmer baseline: https://huggingface.co/datasets/pratikgx/muse-glimmer-15-30b-m5-pro-mac-mini-bench ([note](2026-12-18-muse-glimmer-15-30b.md))
- Mac mini Qwen4 baseline: https://huggingface.co/datasets/pratikgx/qwen4-35b-a3b-m5-pro-mac-mini-bench ([note](2026-12-03-qwen4-35b-a3b.md))
- Results: [results/2026-12-26-m5-max-vs-m5-pro-showdown.csv](../results/2026-12-26-m5-max-vs-m5-pro-showdown.csv), [results/2026-12-26-m5-max-vs-m5-pro-showdown.json](../results/2026-12-26-m5-max-vs-m5-pro-showdown.json)

Measurements: CC BY 4.0, attribution Pratik Gandhi.
