# 2026-12-28: Meta FAIR Stem Fission on my 64GB M5 Pro Mac mini and my 128GB M5 Max MacBook Pro

**Headline:** On my 128GB M5 Max MacBook Pro, Meta FAIR's Stem Fission v1-Small split a 3-minute song into vocals, drums, bass and other in 12.77 s, 14.10x faster than real time. On my 64GB M5 Pro Mac mini the same split took 22.55 s, 7.98x real time. v1-Large at medium quality took 185.20 s on the M5 Max and 262.13 s on the Mac mini for the same 3-minute song. All of these runs were bf16 on the Apple GPU (MPS).

Stem Fission is by [Meta FAIR](https://huggingface.co/facebook/stem-fission), released under the MIT license. All credit goes to them. This is an independent measurement.

- Weights: https://huggingface.co/facebook/stem-fission
- Code: https://github.com/facebookresearch/stem-fission
- Paper: https://arxiv.org/abs/2612.27694

## Models

| Model | Parameters | On disk | Default quality |
|---|---:|---:|---|
| v1-Small | 444M | 1.77 GB | medium (1 pass, 2x overlap) |
| v1-Large | 1,034M | 4.14 GB | highest (3 refinement passes, 4x overlap) |

v1-Large runs one separator each for vocals, drums and bass, and builds "other" as the mix minus those three. v1-Small predicts all 4 stems together. I did not test the dereverb model.

## Precision

- Main runs: **bf16 on MPS**, set explicitly in Python.
- On a Mac the library default is fp32 without CUDA, and the `stem-fission` command line has no dtype option, so `stem-fission song.wav --device mps` runs in fp32. MPS has to be requested with `--device mps`.
- I also ran v1-Small in fp32. bf16 was about 2.7x to 2.9x faster.

## 1. Speed

Median of 3 timed runs after 1 discarded warmup. Separation step only, model already loaded.

| Mac | Model | Quality | Track | Timed runs (s) | Median (s) | Spread | x real time |
|---|---|---|---|---|---:|---:|---:|
| M5 Pro Mac mini | v1-Small | medium (default) | 30 s | 4.27, 4.25, 4.26 | 4.26 | 0.3% | 7.05x |
| M5 Pro Mac mini | v1-Small | medium (default) | 3:00 | 22.55, 22.58, 22.47 | 22.55 | 0.5% | 7.98x |
| M5 Pro Mac mini | v1-Small | medium (default) | 5:00 | 37.31, 36.41, 36.39 | 36.41 | 2.5% | 8.24x |
| M5 Max MacBook Pro | v1-Small | medium (default) | 30 s | 2.13, 2.15, 2.22 | 2.15 | 4.2% | 13.94x |
| M5 Max MacBook Pro | v1-Small | medium (default) | 3:00 | 12.77, 12.71, 12.78 | 12.77 | 0.6% | 14.10x |
| M5 Max MacBook Pro | v1-Small | medium (default) | 5:00 | 21.33, 21.42, 21.33 | 21.33 | 0.5% | 14.06x |
| M5 Pro Mac mini | v1-Large | medium | 30 s | 49.48, 50.26, 49.39 | 49.48 | 1.7% | 0.61x |
| M5 Pro Mac mini | v1-Large | medium | 3:00 | 268.38, 255.74, 262.13 | 262.13 | 4.8% | 0.69x |
| M5 Max MacBook Pro | v1-Large | medium | 30 s | 35.58, 35.91, 35.99 | 35.91 | 1.1% | 0.84x |
| M5 Max MacBook Pro | v1-Large | medium | 3:00 | 185.35, 184.21, 185.20 | 185.20 | 0.6% | 0.97x |
| M5 Pro Mac mini | v1-Large | highest (default) | 30 s | 338.59, 289.86, 302.89 | 302.89 | 16.1% | 0.10x |
| M5 Max MacBook Pro | v1-Large | highest (default) | 30 s | 208.11, 210.39, 209.98 | 209.98 | 1.1% | 0.14x |

fp32, v1-Small, medium quality:

| Mac | Track | Median (s) | x real time |
|---|---|---:|---:|
| M5 Pro Mac mini | 30 s | 12.03 | 2.49x |
| M5 Pro Mac mini | 3:00 | 61.99 | 2.90x |
| M5 Max MacBook Pro | 30 s | 7.09 | 4.23x |
| M5 Max MacBook Pro | 3:00 | 36.95 | 4.87x |

On a 3:00 song, the M5 Max was 1.77x faster than the M5 Pro Mac mini with v1-Small, and 1.42x faster with v1-Large at medium quality.

## 2. Memory (bf16 on MPS)

| Model | Peak process memory, RSS (Mac mini / M5 Max) | Peak MPS driver memory (Mac mini / M5 Max) | Meta stated vRAM at bf16 |
|---|---|---|---|
| v1-Small | 3.52 GB / 3.86 GB | 7.29 GB / 7.29 GB | 4 GB |
| v1-Large | 3.68 GB / 3.68 GB | 11.97 GB / 12.18 GB | 7 GB |

Peak MPS driver memory is the highest value across all runs of that model on that Mac.

## 3. Stem checks (synthetic, not a quality benchmark)

Every output had 4 stems as 32-bit float WAV files at 44.1 kHz, with exactly the input length. Both Macs gave the same scores.

| Check on the 30 s synthetic mix | v1-Small, medium | v1-Large, medium | v1-Large, highest |
|---|---:|---:|---:|
| Drums SI-SDR vs synthetic ground truth | 29.27 dB | 30.34 dB | 31.90 dB |
| Bass SI-SDR vs synthetic ground truth | 23.81 dB | 24.59 dB | 32.63 dB |
| Sum of the 4 stems vs the input mix | -44.8 dB | about -166.6 dB | about -166.6 dB |

The test audio is a synthetic mix I generated. Its "vocals" are a synth lead, not a real singing voice, and the model puts that lead in "other". So I do not draw any conclusion about vocal quality, and the drums and bass SI-SDR are sanity checks only.

## Setup

- 64GB Mac mini: Apple M5 Pro, 20 GPU cores, macOS 27.3.1, Python 3.12.15. A background app was running during the tests.
- 128GB MacBook Pro: Apple M5 Max, 40 GPU cores, macOS 27.3.1, Python 3.12.16. A background app was paused at my request.
- Both Macs were on AC power for every timed run.
- Runtime: stem-fission 1.0.0, PyTorch 2.16.0, torchaudio 2.11.1
- Test audio: synthetic mixes, 44.1 kHz stereo, 30 s, 3:00 and 5:00, identical on both Macs
- Command example: `~/launch-benchmarks/stem-fission-venv/bin/python bench.py --model v1-Small --dtype bf16 --tracks synth_30s,synth_3min,synth_5min --runs 3 --warmup 1 --tag mini`

## Meta's published numbers

From Meta's [paper](https://arxiv.org/abs/2612.27694) and [README](https://github.com/facebookresearch/stem-fission):

- Quality: 14.97 dB average cSDR on MUSDB18-HQ (vocals 15.30, drums 16.84, bass 15.68, other 12.05), and 14.48 dB under the strict joint protocol.
- Speed: a 3-minute song, all 4 stems, took 26.4 s on an NVIDIA B300 (6.8x real time) and 71.8 s on an NVIDIA RTX PRO 6000 (2.5x real time).
- The README says v1-Small "runs around 40x faster than the large model".

The NVIDIA speed figures are not an apples-to-apples comparison with my Mac results: different hardware, and Meta does not state the precision or quality setting for those timings.

## Caveats

- Synthetic mix with a synth lead instead of a real voice, so no vocal quality conclusion.
- Drums and bass SI-SDR are sanity checks only.
- The Mac mini v1-Large highest 30 s runs spread 16.1%. Every other spread was under 7%.
- v1-Large at its default highest quality was timed on the 30 s clip only, not on full songs. v1-Large was not timed on the 5:00 track at any quality.
- Timing excludes model loading (0.4 to 1.0 s) and writing output files. Energy use was not measured.

## Charts

![M5 Max vs M5 Pro speed on a 3-minute song](img/2026-12-28-stem-fission-m5-pro-m5-max-chart1_m5max_vs_m5pro_speed.png)

![Separation time vs song length](img/2026-12-28-stem-fission-m5-pro-m5-max-chart2_song_length_scaling.png)

![Benchmark receipt](img/2026-12-28-stem-fission-m5-pro-m5-max-chart3_memory_quality_receipt.png)

## Links

- Dataset (data, raw outputs, scripts, test audio, charts): https://huggingface.co/datasets/pratikgx/stem-fission-m5-pro-m5-max-bench
- Results: [results/2026-12-28-stem-fission-m5-pro-m5-max.csv](../results/2026-12-28-stem-fission-m5-pro-m5-max.csv)
- Model: https://huggingface.co/facebook/stem-fission

Credit to Meta FAIR for Stem Fission. Measurements: CC BY 4.0, attribution Pratik Gandhi.
