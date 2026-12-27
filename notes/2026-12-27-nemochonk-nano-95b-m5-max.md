# 2026-12-27: Mistral NemoChonk-Nano-95B-A7B-Preview (oQ4e-mtp) on my 128GB M5 Max MacBook Pro

**Headline:** On my 128GB M5 Max MacBook Pro, Mistral's NemoChonk-Nano-95B-A7B-Preview (95.2B total, 6.7B active MoE) in the oQ4e-mtp MLX build generated 70.90 tok/s at 512 context and still 60.45 tok/s at 64K context, and scored 53/53 on my fixed quality suite v1. Peak MLX memory was 57.97 GB at 512 and 62.63 GB at 64K, more than a 64GB Mac can hold.

NemoChonk-Nano-95B-A7B-Preview is by [Mistral AI](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview). The oQ4e-mtp MLX build and the oMLX runtime are community work built on it. All credit goes to them. This is an independent measurement.

## Precision

**oQ4e-mtp**: 4.667 effective bits/weight; 93.3% native MXFP4 routed experts, 5.0% affine 8-bit, 1.75% BF16; 58.44 GB on disk, 56.62 GB loaded without the MTP head. The routed experts stay in Mistral's native MXFP4 format, so there is no plain 8-bit MLX version of this build.

## 1. Speed and memory

Median of 3 timed runs at each context, 256 generated tokens, temperature 0, plain decode (MTP off), reasoning_effort=low. Effective bandwidth is a model-geometry estimate, not a hardware counter.

| Context | Prompt tok/s | Generation tok/s | Generation runs (tok/s) | TTFT (s) | Peak MLX memory (GB) | Est. effective bandwidth GB/s (% of 614) |
|---|---:|---:|---|---:|---:|---:|
| 512 | 2,368.3 | 70.90 | 70.93 / 70.90 / 70.44 | 0.216 | 57.97 | 386.4 (62.9%) |
| 4K | 2,677.8 | 66.66 | 66.66 / 66.72 / 66.42 | 1.530 | 60.20 | 364.2 (59.3%) |
| 16K | 2,376.9 | 65.65 | 65.74 / 65.65 / 65.40 | 6.893 | 60.32 | 358.6 (58.4%) |
| 32K | 2,266.2 | 64.93 | 64.93 / 64.93 / 64.71 | 14.460 | 61.12 | 354.7 (57.8%) |
| 64K | 1,916.5 | 60.45 | 61.50 / 60.45 / 59.06 | 34.195 | 62.63 | 330.3 (53.8%) |

The model loaded in 6.8 s. The full benchmark, including the quality suite, took 639 s.

## 2. Fixed quality suite v1: 53/53

| Test | Score |
|---|---:|
| Math (word problems) | 20/20 |
| Code (Python, unit tested) | 10/10 |
| Instruction following (format rules) | 10/10 |
| Tool calling (function calls) | 5/5 |
| Needle recall (5 depths at 32K, 3 depths at 64K) | 8/8 |
| **Total** | **53/53** |

## Setup

- Hardware: MacBook Pro (Mac17,11), Apple M5 Max, 18 CPU cores, 40 GPU cores, 128GB unified memory, 614 GB/s, macOS 27.3.1
- Power: battery the whole time, 36% at start, 16% at end, discharging. No thermal or performance warnings recorded
- Model: [mlx-community/NemoChonk-Nano-95B-A7B-Preview-oQ4e-mtp](https://huggingface.co/mlx-community/NemoChonk-Nano-95B-A7B-Preview-oQ4e-mtp)
- Runtime: oMLX 0.8.9 (Mistral Large 5 loader), mlx 0.32.5, mlx_lm 0.32.3.dev8, Python 3.12.16
- Settings: temperature 0, seed 0, reasoning_effort=low, MTP disabled (plain decode), prefill step 2048
- Command: `~/launch-benchmarks/.venv-nemochonk/bin/python scripts/bench_nemochonk.py` (the script reads the model path and output folder from environment variables)

## Caveats

- The run was on battery power (36% to 16%), with zero thermal or performance warnings. AC power could differ.
- NemoChonk has no thinking-off switch, so it ran with reasoning_effort=low.
- MTP was disabled, so this is a plain decode baseline. MTP speculative decoding was not tested.
- Effective bandwidth is a model-geometry estimate, not a hardware counter.
- The 64K generation runs spread 4.0%, more than the 0.3% to 0.7% at shorter contexts.
- Only the oQ4e-mtp build was run. Text only; vision input was not tested. Energy use was not measured.

## Charts

![Speed across context lengths](img/2026-12-27-nemochonk-nano-95b-m5-max-chart1_context_scaling_curves.png)

![Memory footprint and estimated bandwidth](img/2026-12-27-nemochonk-nano-95b-m5-max-chart2_memory_and_bandwidth.png)

![Quality scorecard and time to first token](img/2026-12-27-nemochonk-nano-95b-m5-max-chart3_quality_scorecard_ttft.png)

The charts also show my earlier M5 Max runs of Qwen4-35B-A3B and Muse-Glimmer-1.5-30B (both MLX 4-bit) as reference points. Those are different models and settings, not a controlled comparison.

## Links

- Dataset (data, raw outputs, logs, scripts, suite, charts): https://huggingface.co/datasets/pratikgx/nemochonk-nano-95b-m5-max-bench
- Results: [results/2026-12-27-nemochonk-nano-95b-m5-max.csv](../results/2026-12-27-nemochonk-nano-95b-m5-max.csv), [results/2026-12-27-nemochonk-nano-95b-m5-max.json](../results/2026-12-27-nemochonk-nano-95b-m5-max.json)
- Earlier M5 Max reference runs: [notes/2026-12-26-m5-max-vs-m5-pro-showdown.md](2026-12-26-m5-max-vs-m5-pro-showdown.md)
- Model: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview

Credit to Mistral AI for NemoChonk-Nano-95B-A7B-Preview. Measurements: CC BY 4.0, attribution Pratik Gandhi.
