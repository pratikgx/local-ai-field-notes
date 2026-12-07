# Ai2 Olmicro base models on a 64GB M5 Pro Mac mini

Date: 30 November 2026 (America/Vancouver)

I ran all five of [Ai2's new Olmicro base models](https://huggingface.co/collections/allenai/olmicro-6afa148b120d5e7cae0286e1) on my 64GB M5 Pro Mac mini: [275M](https://huggingface.co/allenai/olmicro-275m-base), [450M](https://huggingface.co/allenai/olmicro-450m-base), [810M](https://huggingface.co/allenai/olmicro-810m-base), [1.4B](https://huggingface.co/allenai/olmicro-1.4b-base), and [2.7B](https://huggingface.co/allenai/olmicro-2.7b-base). They are Apache 2.0, with a 64k context window, a hybrid of 80% Gated DeltaNet and 20% full attention, and no positional encodings.

There is no MLX build yet. mlx-lm 0.32.2 has no `olmicro` type, and `mlx_lm convert` failed. This run used the official PyTorch path on the Mac's GPU: PyTorch 2.11.0 on MPS, bfloat16, SDPA, `trust_remote_code`, transformers 5.15.1. The CUDA linear-attention kernels are not available here, so Gated DeltaNet used the built-in PyTorch fallback. A background app was left running and was not paused.

Ai2's published OlmoBaseEval figure (56.5 for 2.7B versus 56.7 for SmolLM3 3B) is their claim and was not repeated here.

## Headline

All five sizes completed official load, speed, short completion, and needle tests at 512 and 8,192 tokens. Every size retrieved a fixed needle at 8,192 tokens at the start, middle and end (3/3).

Olmicro 2.7B loaded in 2.47 seconds. At 512 tokens it prefills at 841 tok/s and decodes at 13.36 tok/s, with 0.060 GiB of context memory. At 8,192 tokens that is 871 tok/s prefill and 9.05 tok/s decode, with 0.235 GiB of context memory.

A 32,768-token timed prefill of the 2.7B model ran out of memory and was not finished. A 65,536-token prefill was not run.

![Decode speed](img/2026-11-30-allenai-olmicro-base-decode.png)

![Prefill speed](img/2026-11-30-allenai-olmicro-base-prefill.png)

![Context memory](img/2026-11-30-allenai-olmicro-base-memory.png)

![Needle retrieval](img/2026-11-30-allenai-olmicro-base-needles.png)

## Speed and memory

Temperature 0, seed 42, 256 generated tokens, one discarded warmup, then the median of 3 timed runs. Spread is `(max - min) / median`. Prefills at 512 and 8,192 were a single forward pass. Context memory is the measured OlmicroDynamicCache after prefill (KV plus recurrent and conv state), not whole-process RSS.

| Model | Params | Load | 512 prefill | 512 decode | 512 context mem | 8,192 prefill | 8,192 decode | 8,192 context mem | 8k needles |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 275M | 275,493,760 | 2.48 s | 9,344 tok/s | 85.8 tok/s | 0.012 GiB | 10,516 tok/s | 76.3 tok/s | 0.070 GiB | 3/3 |
| 450M | 454,166,976 | 2.47 s | 3,783 tok/s | 37.5 tok/s | 0.018 GiB | 3,461 tok/s | 34.7 tok/s | 0.106 GiB | 3/3 |
| 810M | 810,354,816 | 2.42 s | 1,692 tok/s | 30.1 tok/s | 0.030 GiB | 1,908 tok/s | 19.05 tok/s | 0.118 GiB | 3/3 |
| 1.4B | 1,422,110,720 | 2.44 s | 1,490 tok/s | 23.1 tok/s | 0.040 GiB | 1,904 tok/s | 20.7 tok/s | 0.157 GiB | 3/3 |
| 2.7B | 2,688,613,632 | 2.47 s | 841 tok/s | 13.36 tok/s | 0.060 GiB | 871 tok/s | 9.05 tok/s | 0.235 GiB | 3/3 |

KV growth is exact: 8 KiB/token (275M), 12 KiB/token (450M and 810M), 16 KiB/token (1.4B), and 24 KiB/token (2.7B). For 2.7B, recurrent state is a fixed 0.047 GiB and conv state is a fixed 1,179,648 bytes. That arithmetic is 1.55 GiB at 65,536 tokens, which matches Ai2's published context-memory figure. It was not measured with a live 65,536-token prefill.

## Spreads

275M and 2.7B at 512 and 8,192 were measured in the morning. 450M, 810M and 1.4B were measured in the afternoon with the background app still running and often busy, so some of those spreads are wide. Official figures stay the median.

- 275M 512 prefill spread 14.5%
- 450M 512 prefill 14.8%; 8,192 decode 16.2%
- 810M 512 prefill 23.3%; 8,192 decode 23.2%
- 1.4B 512 prefill 115% (1,367 / 3,085 / 1,490 tok/s); 8,192 prefill 44.6%; 8,192 decode 39.7%
- 2.7B load-time spread 22% (2.455 / 2.467 / 3.001 s)

## Long context

The 32,768-token and 65,536-token official GPU runs were not completed.

A single-forward 32,768-token prefill of the 2.7B model failed while allocating a 68,719,476,736-byte Metal buffer. A later 256-token chunked retry reached 20,480 of 32,768 tokens, then the process grew to 47.03 GiB of resident pages and was killed by the operating system (low-swap). An earlier 2,048-token chunked attempt the same morning also ran out of memory (43.17 GiB resident) and the machine rebooted. After the afternoon retry there was no reboot. A 65,536-token prefill was not run on any size.

## Completions

Short greedy completions (temperature 0, 48 new tokens) were a sanity check for these base models. 2.7B, 1.4B and 810M completed Paris, "the derivative of x squared is 2x", a correct recursive Fibonacci, gold as Au, and water freezing at 0°C. 450M and 275M were more mixed, as expected for smaller base models, though both produced a correct recursive Fibonacci and identified gold as Au.

The needle sentence was: "The secret codeword for project Maple Gate is lantern-violet-92."

## Caveats

- A background app was running for every official timed measurement.
- Afternoon spreads on 450M, 810M and 1.4B are wide. Use the medians.
- 32,768-token and 65,536-token timed prefills were not finished. The 1.55 GiB figure at 65,536 tokens is arithmetic, not a live 64k measurement.
- This is a speed, memory, short-completion and small needle probe, not OlmoBaseEval.
- Official PyTorch MPS only. There is no MLX build in this run.

Exact commands, raw runs and all five charts are in the Hugging Face dataset below.

## Licenses and credit

Measurements and this note: **CC BY 4.0**, attribution **Pratik Gandhi**. [License text](https://creativecommons.org/licenses/by/4.0/).

No weights are redistributed.

Credit to the Allen Institute for AI for Olmicro. The models are Apache 2.0.

## Data

- Hugging Face: [pratikgx/olmicro-base-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/olmicro-base-m5-pro-mac-mini-bench)
