# Fish Audio Realtime1-Mini on a 64GB M5 Pro Mac mini

Date: 14 December 2026, about 10:20 AM to 10:45 AM PT (America/Vancouver), within hours of the launch

Local bench of [fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) (36B total / 3B active MoE, speech in, text or tool call out, Fish Audio Community License 1.1) and its turn detector [fishaudio/realtime1-mini-atd](https://huggingface.co/fishaudio/realtime1-mini-atd) on my 64GB M5 Pro Mac mini: MLX 4-bit and 8-bit (own builds, not uploaded), and Fish's official PyTorch code for the turn detector. The headline numbers are from a clean second pass with a background app paused at Pratik's request. The first pass, with that app running, is kept and labeled.

The public dataset is [pratikgx/fish-realtime1-mini-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/fish-realtime1-mini-m5-pro-mac-mini-bench) ([hf.co short link](https://hf.co/datasets/pratikgx/fish-realtime1-mini-m5-pro-mac-mini-bench)). The summary numbers are also in [results/2026-12-14-fish-audio-realtime1-mini.csv](../results/2026-12-14-fish-audio-realtime1-mini.csv) and [results/2026-12-14-fish-audio-realtime1-mini.json](../results/2026-12-14-fish-audio-realtime1-mini.json).

## Headline

| Build | Weights | 8.4 s clip to first token | 57 s clip to first token | Gen tok/s | Peak memory (57 s clip) |
|---|---|---|---|---|---|
| MLX 4-bit (g64, about 4.5 bpw) | 19.5 GB | 153 ms | 437 ms | 105 to 106 | 22.1 GB |
| MLX 8-bit (g64, about 8.5 bpw) | 36.8 GB | 198 ms | 516 ms | 65 to 67 | 39.5 GB |
| Full precision (bf16) | 67.4 GB of weights | not run, does not fit in 64GB | | | |

Median of 3 timed runs after 1 warmup, thinking off, greedy. First token is measured from raw audio already in memory (mel, audio encoder, prefill, first generated token). Turn detector: 126 ms per 320 ms chunk (real-time factor 0.39), 19.6 GB.

Quality sanity check (5 prompts): both builds transcribed the 57 s clip word for word and the 8.4 s clip exactly, made a valid and correct tool call (book_table, Hawksworth, 4, 7:30 PM) and answered the spoken math question correctly.

## Setup

Hardware: Apple M5 Pro, 64GB unified memory, Mac mini, macOS 27.2.1, AC power.

| Software | Version |
|---|---|
| mlx | 0.32.4 |
| mlx-lm | 0.32.2 (plus a 12 line local `fish_omni` loader shim) |
| Audio encoder | my own MLX port (`suite/audio_encoder.py` in the dataset) |
| Turn detector | PyTorch 2.15 on MPS, transformers 5.19, Fish's official code |

Thinker revision `ef956067ef3ec89fc59d9391719b5472854d8a59`, ATD revision `86d58f08907d3c9f304eff936109f586516fb2d2`.

There is no official MLX or GGUF support for the `fish_omni` architecture yet, and Fish's official serving paths (SGLang-Omni, vLLM-Omni) are CUDA only. The text tower has the Qwen3.5-35B-A3B architecture, so it loads through mlx-lm's Qwen3.5-MoE code with the shim. The causal audio encoder is a port written from the encoder code Fish published in the ATD repo. The multi-token-prediction head is not used, so there is no speculative decoding.

## Results: MLX 4-bit (median of 3, clean runs)

| Task | First token | Audio encoder | Prompt tok/s | Gen tok/s | Peak memory |
|---|---|---|---|---|---|
| Transcribe 8.4 s clip | 153 ms | 23 ms | 1104 | 104.9 | 21.2 GB |
| Transcribe 57.3 s clip | 437 ms | 105 ms | 2344 | 106.1 | 22.1 GB |
| Voice agent reply, 8.4 s clip | 153 ms | 23 ms | 1114 | 105.3 | 21.2 GB |
| Tool call, 3.5 s clip | 257 ms | 13 ms | 2010 | 105.3 | 21.8 GB |
| Spoken math, 5.7 s clip | 170 ms | 20 ms | 641 | 93.3 | 21.1 GB |

## Results: MLX 8-bit (median of 3, clean runs)

| Task | First token | Audio encoder | Prompt tok/s | Gen tok/s | Peak memory |
|---|---|---|---|---|---|
| Transcribe 8.4 s clip | 198 ms | 24 ms | 823 | 67.0 | 38.4 GB |
| Transcribe 57.3 s clip | 516 ms | 108 ms | 1908 | 67.3 | 39.5 GB |
| Voice agent reply, 8.4 s clip | 202 ms | 25 ms | 816 | 64.8 | 38.5 GB |
| Tool call, 3.5 s clip | 329 ms | 14 ms | 1561 | 65.2 | 39.0 GB |
| Spoken math, 5.7 s clip | 221 ms | 21 ms | 480 | 59.0 | 38.4 GB |

Short prompts are only 96 to 145 tokens, so their prompt tok/s understates the speed. The tool prompt is 490 tokens because it includes three tool definitions.

![Time to first token](img/2026-12-14-fish-audio-realtime1-mini-time_to_first_token.png)

![Generation speed](img/2026-12-14-fish-audio-realtime1-mini-generation_speed.png)

![Memory](img/2026-12-14-fish-audio-realtime1-mini-memory.png)

## Thinking on (the model's default), 8.4 s voice agent reply

| Build | Thinking tokens before the reply | First token | Reply starts (end of thinking) |
|---|---|---|---|
| MLX 4-bit | 126 | 153 ms | 1.32 s |
| MLX 8-bit | 212 | 201 ms | 3.37 s |

## Turn detector

Fish's official quickstart code on Apple MPS in float32 (the official code uses float32 off CUDA): median 126 ms per 320 ms chunk on the 8.6 s sample and 127 ms on the 34.5 s multi-turn sample, 19.6 GB of MPS memory. It matched Fish's reference fixture on 26 of 26 chunks. Timings were identical with and without the background app.

## Earlier pass with the background app running

The first pass is within about 1 to 9% of the clean one. For 4-bit: 155 ms and 462 ms to first token (8.4 s and 57 s clips), 101 to 104 tok/s. For 8-bit: 204 ms and 524 ms, 64 to 67 tok/s. Memory was identical. Both passes are in `results/2026-12-14-fish-audio-realtime1-mini.csv`.

## Method

- Suite fish-audio-spoken-v1 (`suite/run_suite.py` in the dataset): five fixed spoken prompts, same audio files for every build, made with macOS `say -v Samantha -r 175` (the long clip is the first part of the public domain Gettysburg Address). Thinking off with `enable_thinking=false`, greedy decoding, 1 warmup plus 3 timed runs, median.
- Quality: transcripts scored against the known text, tool call checked for name and arguments, math answer checked.
- Memory: MLX peak memory, which includes the 1.3 GB bf16 audio encoder.

### Exact commands

```
python -m mlx_lm convert --hf-path models/realtime1-mini-thinker -q --q-bits 4 --q-group-size 64 --mlx-path models/fish-realtime1-mini-thinker-mlx-4bit
python -m mlx_lm convert --hf-path models/realtime1-mini-thinker -q --q-bits 8 --q-group-size 64 --mlx-path models/fish-realtime1-mini-thinker-mlx-8bit
python suite/extract_audio.py models/realtime1-mini-thinker models/audio_encoder.safetensors
python suite/run_suite.py --model models/fish-realtime1-mini-thinker-mlx-4bit --orig models/realtime1-mini-thinker --audio-enc models/audio_encoder.safetensors --audio-dir audio --label clean-mlx-4bit --out results/clean-mlx-4bit.json --runs 3 --think-test
(same with 8bit)
cd models/realtime1-mini-atd && python ../../suite/atd_bench.py mps ../../results/clean-atd-mps.json
```

## Caveats

- Not an official runtime, and no bit-for-bit comparison against Fish's reference implementation. Correctness was checked by transcript accuracy and tool-call validity only.
- The whole clip is encoded at once. Fish's production stack streams audio in 1 second blocks with persistent sessions and 3-token speculative decoding. Fish's own serving numbers (77 to 85 ms to first token and 367 tok/s on a B200, earlier checkpoint) are a different setup and are not comparable.
- Clean synthetic speech, not noisy phone calls. Five prompts is a sanity check, and Fish's published benchmark numbers were not reproduced.
- Greedy decoding differs from Fish's recommended sampling. Thinking-on numbers are one 8.4 s prompt only.
- The 4-bit and 8-bit quality was only checked on these five prompts, so it cannot separate the two.
- The effective bandwidth estimate (about 185 GB/s for 4-bit, 210 to 217 GB/s for 8-bit, against Apple's 307 GB/s for this chip) is from model geometry, not a hardware counter.

## Credit

Credit to Fish Audio for Realtime1-Mini and the turn detector, and to the MLX team for MLX and mlx-lm. Measurements: CC BY 4.0, attribution Pratik Gandhi.
