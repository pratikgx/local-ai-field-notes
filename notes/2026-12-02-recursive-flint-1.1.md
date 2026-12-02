# Recursive Flint 1.1 on a 64GB M5 Pro Mac mini

Date: 2 December 2026 (America/Los_Angeles)

I ran Recursive Flint 1.1 on my 64GB M5 Pro Mac mini, macOS 27.2.1, with [mlx-lm](https://github.com/ml-explore/mlx-lm) 0.32.3.dev26+g3c5fda5c2 (git commit `3c5fda5`) and mlx 0.32.5. Two MLX builds: the official [RecursiveSI/flint-v1.1-int4](https://huggingface.co/RecursiveSI/flint-v1.1-int4) (quantization-aware trained int4, group size 32, INT8 embeddings, 25.05 GB) and the community [lmstudio-community/flint-v1.1-MLX-8bit](https://huggingface.co/lmstudio-community/flint-v1.1-MLX-8bit) (a post-training affine 8-bit conversion, group size 64, 42.3 GB). A background app was running. Official BF16 does not fit in 64 GB and was not run. I did not run an Unsloth Q8_0 GGUF, so the 4-bit vs 8-bit comparison could stay on MLX. The 8-bit pack is a different recipe from the official QAT int4, not only a different bit width.

mlx-lm 0.32.2 has no Flint support; this run used mlx-lm from git main. Thinking was left on, which is the default. The lab's published agent-benchmark figures are their claims and were not repeated here. Recommended lab sampling (temperature 1.0, top-p 0.95, top-k 20) was not used for the speed or quality suites.

I also replayed the October Flint 1.0 tasks (a short coding prompt, a 20K-token codebase feature, and a JSON-parser agent loop) so I could compare quality on the same prompts and tests. The 1.0 numbers came from Ollama and a 4-bit GGUF, so the speeds are not like for like.

## Headline

Official MLX int4 decoded at 96.0 tok/s at 512 tokens of context and 72.2 tok/s at 32k (median of 3 after 1 warmup, temperature 0, thinking on, 256 generated tokens). It loaded in 5.4 s and peaked at 25.54 GB of MLX memory at 512 and 27.08 GB at 32k. Community MLX 8-bit decoded at 72.5 tok/s at 512 and 56.3 tok/s at 32k, loaded in 16.4 s, and peaked at 42.78 GB and 44.32 GB.

Both builds scored 20/20 math, 10/10 code, and 10/10 instruction following, and both passed 40/40 tests on the 20,561-token coding task. On the short coding prompt, a clean 5-run median was 101.01 tok/s for int4 and 72.59 tok/s for 8-bit.

The weak spot was the JSON-parser agent loop. Community 8-bit passed on turn 3 after 8, then 4, failing test lines. Official int4 also passed on turn 3, but turn 1 spent the whole 24,000-token budget thinking and wrote no code. The first real int4 draft (turn 2) had 14 failing lines, and that turn saw a 49,143-token prompt because my loop script duplicated unfinished reasoning in the history. Treat the int4 loop result as pessimistic. This is one sample at temperature 0.2.

![Decode vs context](img/2026-12-02-recursive-flint-1.1-decode.png)

![Short prompt, 1.0 vs 1.1](img/2026-12-02-recursive-flint-1.1-short-prompt.png)

![20K-token codebase decode](img/2026-12-02-recursive-flint-1.1-t1-decode.png)

![20K-token codebase tests](img/2026-12-02-recursive-flint-1.1-t1-tests.png)

![JSON-parser failing tests per turn](img/2026-12-02-recursive-flint-1.1-t2-failures.png)

![Needle retrieval](img/2026-12-02-recursive-flint-1.1-needle.png)

## Context sweep

Temperature 0, thinking on, 256 generated tokens, median of 3 timed runs after 1 warmup.

| Build | Context | Prefill tok/s | Decode tok/s | Time to first token | Peak MLX memory |
| --- | ---: | ---: | ---: | ---: | ---: |
| official MLX int4 | 512 | 2,189 | 96.0 | 0.24 s | 25.54 GB |
| official MLX int4 | 4k | 2,520 | 92.5 | 1.63 s | 26.26 GB |
| official MLX int4 | 16k | 2,199 | 83.9 | 7.47 s | 26.59 GB |
| official MLX int4 | 32k | 1,997 | 72.2 | 16.44 s | 27.08 GB |
| community MLX 8-bit | 512 | 1,946 | 72.5 | 0.26 s | 42.78 GB |
| community MLX 8-bit | 4k | 2,692 | 70.4 | 1.53 s | 43.48 GB |
| community MLX 8-bit | 16k | 2,186 | 64.0 | 7.51 s | 43.83 GB |
| community MLX 8-bit | 32k | 1,999 | 56.3 | 16.42 s | 44.32 GB |

Estimated effective bandwidth (a geometry estimate, not a hardware counter; peak 307 GB/s) rose from 159.1 GB/s (51.8%) at 512 to 186.5 GB/s (60.7%) at 32k for int4, and from 199.2 GB/s (64.9%) to 206.9 GB/s (67.4%) for 8-bit.

## Quality and needle retrieval

Both builds: math 20/20, code 10/10, instruction following 10/10, no unclosed thinking blocks.

Needle retrieval used a 1,024-token answer cap. int4 passed 4/5 at 32k (miss at 70%) and 1/3 at 64k (hit only at 75%). 8-bit passed 4/5 at 32k (miss at 90%) and 1/3 at 64k (hit only at 75%). Several misses still had the passphrase in the thinking text; those are the answer cap running out, not a failure to find it. The 64k misses at 25% (both builds) and at 50% (int4) never mention it in the visible reasoning before the cap.

## Flint 1.0 vs 1.1

October's Flint 1.0 run used Ollama and a 4-bit GGUF on this same Mac. These 1.1 numbers are MLX. Speeds are not comparable like for like. The prompts and the 40 T1 tests are the same.

| Test | 1.0 (Ollama 4-bit GGUF) | 1.1 official MLX int4 | 1.1 community MLX 8-bit | Apples to apples? |
| --- | --- | --- | --- | --- |
| Short coding prompt, decode | 115 tok/s | 101.01 tok/s (5-run median) | 72.59 tok/s (5-run median) | No. Runtime and quant differ. 1.0 left temperature to the server; 1.1 used temperature 0. |
| 20K-token codebase, prefill | about 10.8 s (published as 11 s; 1,910 tok/s on 20,562 tokens) | 10.27 s (2,003 tok/s on 20,561 tokens) | 13.56 s (1,517 tok/s) | Same prompt text, token count off by one. Different runtime. |
| 20K-token codebase, decode | 87.5 tok/s | 71.3 tok/s | 52.6 tok/s | No. Different runtime and quant. |
| Feature added, tests passed | 40/40 | 40/40 | 40/40 | Yes, same prompt and tests, temperature 0.2. One sample each. |
| JSON parser, first draft | 13 failing tests | No code on turn 1. First real draft (turn 2) had 14 failing lines | 8 failing lines on turn 1 | Same prompt and tests. See the headline for the int4 loop caveat. |
| JSON parser, rounds to pass | 1 fix round (the published loop was seeded with an earlier attempt) | Passed on turn 3 | Passed on turn 3 | Partly. 1.0's published loop was seeded; 1.1 ran one scripted loop from scratch. |
| Peak memory | not measured | 25.54 to 27.08 GB on the context sweep | 42.78 to 44.32 GB | n/a |

The 8-bit short-prompt 3-run median in the original pipeline was 36.43 tok/s, because two of the three runs were slowed by the background app. The 5-run rerun (72.59 tok/s) is the number in the table. int4 was stable (101.37 in the 3-run, 101.01 in the 5-run).

## Caveats

- A background app was running for every measurement.
- Official int4 is QAT. Community 8-bit is a post-training conversion.
- Flint 1.0 speeds are Ollama GGUF, not MLX.
- The int4 T2 turn-2 prompt was inflated by a history-duplication bug in my loop script when thinking never closed. Single sample at temperature 0.2.
- Needle misses with the passphrase only in thinking are answer-cap exhaustion.
- Bandwidth figures are estimates, not a hardware counter.
- Peak memory is MLX's reported peak, not whole-process memory.
- Lab sampling and lab agent benchmarks were not used or reproduced. No tool-calling test.

Exact commands, raw runs, and all 23 charts are in the Hugging Face dataset below.

## Licenses and credit

Measurements and this note: **CC BY 4.0**, attribution **Pratik Gandhi**. [License text](https://creativecommons.org/licenses/by/4.0/).

No weights are redistributed.

Credit to Recursive SI for Flint 1.1, and to the LM Studio community for the 8-bit MLX conversion. The model is Apache 2.0.

## Data

- Hugging Face: [pratikgx/flint-1.1-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/flint-1.1-m5-pro-mac-mini-bench)
- Flint 1.0 note: [notes/2026-10-23-flint.md](2026-10-23-flint.md)
- results/2026-12-02-recursive-flint-1.1.csv / .json
