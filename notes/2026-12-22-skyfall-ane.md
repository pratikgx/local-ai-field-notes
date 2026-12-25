# 2026-12-22: Skyfall v0.2.7 computer-use agent on the Apple Neural Engine on my 64GB M5 Pro Mac mini

**Headline:** On my 64GB M5 Pro Mac mini, Skyfall v0.2.7 with its fine-tuned Gemma 4 E2B on the Neural Engine proposed a vision click in 864.18 ms (median of 3 runs), versus 1,154.05 ms in Kamil's published M4 Pro result. The Neural Engine decide step inside that click took 74.43 ms (82.86 ms published for the M4 Pro), and with the vision cache on, the click took 277.55 ms. On Skyfall's 52 simulated tasks the fine-tune passed 51/52 and stock Gemma 4 E2B passed 49/52 in the same pipeline.

Skyfall and the fine-tune are by [Kamil Pyć](https://github.com/PycKamil/skyfall). Gemma 4, LiteRT-LM and the Core AI backend are by Google and Apple. All credit goes to them. This is an independent measurement.

## Setup

- Hardware: Mac mini, Apple M5 Pro, 64GB unified memory, macOS 27.2.1, AC power
- Skyfall: [PycKamil/skyfall](https://github.com/PycKamil/skyfall) tag v0.2.7, commit `d4dd892`, CLI product built with Swift 6.4.4 (Command Line Tools only)
- Runtime: LiteRT-LM 0.21.0.dev20261217 + Apple Core AI SDK 2.6.0.dev20261218, as pinned by Skyfall v0.2.7
- Fine-tune: [KamilPyc/gemma-4-E2B-skyfall-coreai](https://huggingface.co/KamilPyc/gemma-4-E2B-skyfall-coreai) rev `3b011f7`, `gemma-4-E2B-skyfall_coreai_4k.litertlm` (3.19 GB)
- Stock: `gemma-4-E2B-it_coreai_4k_32k.litertlm` (3.20 GB) from [litert-community/gemma-4-E2B-it-litert-lm](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm)
- A background app was paused at my request during these runs
- Preview, fixture and simulated-app mode only. No Screen Recording, Accessibility or Microphone permissions were used, and nothing was clicked on the real Mac
- Speed: 3 runs of 30 actions per scenario (5 fresh processes for the first request), median of the run medians. Accuracy suites: 3 runs each. Memory: process peak memory footprint (`/usr/bin/time -l`)

## 1. Speed: time to first proposed action

| Scenario | M5 Pro fine-tune p50 (ms) | Kamil M4 Pro published p50 (ms) |
|---|---:|---:|
| Click (vision grounding on GPU) | 864.18 | 1,154.05 |
| Click, vision cache on | 277.55 | 381.47 |
| Answer (full written text) | 1,879.85 | 2,036.85 |
| First request after launch | 55.69 | 121.62 |
| Search (rules) | 0.48 | 0.34 |
| Scroll (rules) | 0.47 | 0.53 |
| Find (rules) | 0.45 | 0.54 |

Inside the click, the Neural Engine decide step took 74.43 ms and GPU vision grounding took 588.06 ms (published M4 Pro: 82.86 ms and 763.53 ms).

## 2. Accuracy: fine-tune vs stock Gemma 4 E2B

| Test | Skyfall fine-tune | Stock Gemma 4 E2B | Kamil M4 Pro published |
|---|---|---|---|
| 52 simulated whole tasks | 51/52, all 3 runs | 49/52, all 3 runs | 51/52 |
| Median task time (ms) | 466.5 | 547.0 | 564 |
| 17-task cascade eval | 10/12 doable correct, 0 wrong actions | 10/12 doable correct, 0 wrong actions | |
| 11 everyday cases | 10 correct instant, 1 not measurable in preview | not run | 10 correct instant, 1 not measurable in preview |

The fine-tune gave up on finder-trash. Stock also gave up on mail-archive and invoice-total. On the 17-task eval both scored the same, but stock asked instead of declining on some absent targets.

## 3. Load and memory

Warm engine load, single request, median of 3: fine-tune 872.2 ms, stock 1,508.2 ms.

Peak memory footprint: fine-tune 1.213 GB in the speed bench and 1.231 GB in the 52 tasks; stock 1.241 GB in the 52 tasks.

## Caveats

- Preview and simulation only, so pass rates compare models and builds, not success on a real Mac. Live desktop control and voice were not tested.
- The M4 Pro numbers are Kamil's published results on a different chip, not runs on my machine.
- The fine-tune is a 4K Core AI bundle and stock is the bucketed 4K-32K bundle, so the fine-tune vs stock comparison is not apples to apples on bundle layout.
- My summary lists a 22.3 s first-ever engine load for the fine-tune, but the saved raw logs do not contain that figure (the act log labelled first-ever reports a load of 862.8 ms). I treat 22.3 s as unverified. Chart 2 shows only the verified warm loads (0.87 s fine-tune vs 1.51 s stock) and the verified peak memory footprints (1.21, 1.23, 1.24 GB). The first stock 52-task run took 158.36 s versus 28.86 s and 28.84 s for the next two runs.
- Energy use was not measured.

## Charts

![Time to first proposed action](img/2026-12-22-skyfall-ane-chart1_latency.png)

![Accuracy, load and memory](img/2026-12-22-skyfall-ane-chart2_accuracy.png)

## Links

- Dataset (data, raw outputs, logs, scripts, charts): https://huggingface.co/datasets/pratikgx/skyfall-ane-m5-pro-mac-mini-bench
- Skyfall: https://github.com/PycKamil/skyfall
- Fine-tune: https://huggingface.co/KamilPyc/gemma-4-E2B-skyfall-coreai

Credit to Kamil Pyć for Skyfall and the fine-tune, and to Google and Apple for Gemma 4, LiteRT-LM and the Core AI backend. Measurements: CC BY 4.0, attribution Pratik Gandhi.
