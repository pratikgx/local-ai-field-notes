# 2026-12-22: Google Gemma 4 E2B on the Apple Neural Engine (Apple Core AI) vs LiteRT Metal GPU on my 64GB M5 Pro Mac mini

**Headline:** On my 64GB M5 Pro Mac mini, Gemma 4 E2B on the Apple Neural Engine through LiteRT's Apple Core AI backend prefilled 1.86x faster than LiteRT's Metal GPU backend at 512 context (7,126 vs 3,823 tok/s), 1.80x faster at 4K (7,308 vs 4,065 tok/s), 1.47x faster at 16K (5,428 vs 3,691 tok/s) and 1.12x faster at 32K (3,679 vs 3,274 tok/s). Metal GPU decoded about twice as fast (82 to 105 vs 40 to 58 tok/s, MTP off), so on a 16K document summarization the Neural Engine finished only 1.06x sooner (5.21 s vs 5.53 s).

Model, runtime and backends by [Google AI Edge](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/), with the Core AI backend built in collaboration with Apple. All credit for Gemma 4, LiteRT-LM and Core AI goes to them. This is an independent measurement.

## Setup

- Hardware: Mac mini, Apple M5 Pro, 64GB unified memory, macOS 27.2.1, AC power, no thermal warnings
- Runtime: `litert-lm-nightly 0.22.0.dev20261220`, `ai-edge-litert-sdk-apple-coreai-nightly 2.6.0.dev20261221`, `coreai-core 1.0.0`, Python 3.12.15
- ANE model: [litert-community/gemma-4-E2B-it-litert-lm](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm) `gemma-4-E2B-it_coreai_4k_32k.litertlm` (3.20 GB, INT4 per-channel QAT Core AI build), `--backend=npu`, `--max-num-tokens=32768`
- GPU model: same repo, `gemma-4-E2B-it.litertlm` (2.48 GB, Gemma 4 mobile QAT mixed 2/4/8-bit), `--backend=gpu`
- Settings: thinking off, speculative decoding (MTP) off, temperature 0, seed 42
- A background app was paused at my request during these runs
- Speed runs: 1 discarded warmup + 3 timed runs, medians reported. Prefill, decode and time to first token come from LiteRT-LM's own benchmark info. Peak memory is the process peak memory footprint (`/usr/bin/time -l`)
- ANE dispatch confirmed in logs (`Initializing Apple CoreAI Dispatch backend`)

## 1. Context sweep (256 generated tokens)

| Context | Prefill ANE | Prefill GPU | Prefill | Decode ANE | Decode GPU | TTFT ANE | TTFT GPU |
|---|---:|---:|---:|---:|---:|---:|---:|
| 512 | 7,126.17 | 3,823.21 | 1.86x | 58.13 | 104.98 | 0.0875 s | 0.1406 s |
| 4K | 7,307.97 | 4,065.23 | 1.80x | 54.76 | 103.22 | 0.5773 s | 1.0146 s |
| 16K | 5,427.70 | 3,690.77 | 1.47x | 40.48 | 93.68 | 3.0405 s | 4.4458 s |
| 32K | 3,679.36 | 3,273.93 | 1.12x | 40.03 | 82.03 | 8.7202 s | 9.7842 s |

## 2. 16K document summarization (15,994-token prompt, about 105-token summary)

| Backend | Prefill tok/s | Decode tok/s | TTFT | Total time |
|---|---:|---:|---:|---:|
| Apple Core AI (ANE) | 5,317.41 | 48.66 | 3.0284 s | 5.2085 s |
| LiteRT Metal GPU | 3,630.55 | 93.73 | 4.4161 s | 5.5306 s |
| ANE vs GPU | 1.46x | 0.52x | 1.46x faster | 1.06x faster |

Google reports on an M4 Pro 48GB MacBook Pro (macOS 27.2.1): 1.5x faster long-context summarization and 13.2x less energy on the Neural Engine than LiteRT's GPU backend.

## 3. Memory, load and quality

Peak memory footprint: ANE 1.19 GB, Metal GPU 3.01 GB (2.52x lower on ANE).

Load: ANE cold first specialization of the 5-bucket 32K Core AI model took 128.99 s (CLI) and 132.49 s (Python engine). Later CLI process starts on this nightly still took about 126 s. Metal GPU: 5.56 s cold, 0.45 s warm.

Fixed suite v1 quality, thinking off, greedy (tool-calling tasks not run):

| Backend | Math /20 | Code /10 | Instructions /10 | 16K needles /5 | Total /45 |
|---|---:|---:|---:|---:|---:|
| Apple Core AI (ANE) | 20 | 10 | 9 | 5 | 44 |
| LiteRT Metal GPU | 19 | 8 | 9 | 5 | 41 |

## Caveats

- Not apples to apples on quantization: the ANE file is 3.20 GB (INT4 per-channel QAT) and the GPU file is 2.48 GB (mobile mixed 2/4/8-bit QAT), so quality differences may come from the builds.
- Google's M4 Pro energy claim was not reproduced: I did not run `sudo powermetrics`.
- At 32K on the filler prompt, the GPU run stopped after 7 generated tokens while ANE generated all 256, so 32K is compared on prefill, decode and TTFT, not wall time.
- MTP was off on both backends, matching Google's blog setup.
- ANE maximum resident set size peaked at 4.61 GB during specialization, while the peak memory footprint during inference was 1.19 GB.

## Charts

![Context sweep and 16K summarization](img/2026-12-22-gemma-4-e2b-coreai-chart1_context_and_summarization.png)

![Memory, load overhead and quality parity](img/2026-12-22-gemma-4-e2b-coreai-chart2_memory_load_quality.png)

## Links

- Dataset (data, raw outputs, logs, script, charts): https://huggingface.co/datasets/pratikgx/gemma-4-e2b-coreai-m5-pro-mac-mini-bench
- Google blog: https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/
- LiteRT-LM on NPU, Apple: https://developers.google.com/edge/litert/next/litert_lm_npu#apple
- Models: https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm

Credit to Google and Apple for Gemma 4, LiteRT-LM and the Core AI backend. Measurements: CC BY 4.0, attribution Pratik Gandhi.
