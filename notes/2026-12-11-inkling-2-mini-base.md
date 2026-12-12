# Inkling 2 Mini Base on a 64GB M5 Pro Mac mini

Date: 11 December 2026, 4:23 PM to 5:06 PM PT (America/Vancouver)

Local bench of [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) (26.4B total / 5.4B active looped MoE, Apache 2.0, 512K context, pretrained base model) on my 64GB M5 Pro Mac mini: the official mixed NVFP4/MXFP8 weights in MLX, and the community Q4_K_M GGUF in llama.cpp. A background app was paused at Pratik's request for the whole run and resumed afterwards.

The public dataset is [pratikgx/inkling-2-mini-base-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/inkling-2-mini-base-m5-pro-mac-mini-bench) ([hf.co short link](https://hf.co/datasets/pratikgx/inkling-2-mini-base-m5-pro-mac-mini-bench)). The summary numbers are also in [results/2026-12-11-inkling-2-mini-base.csv](../results/2026-12-11-inkling-2-mini-base.csv) and [results/2026-12-11-inkling-2-mini-base.json](../results/2026-12-11-inkling-2-mini-base.json).

## Headline

| Arm | Runtime | Gen tok/s 512 | Gen tok/s 4K | Gen tok/s 32K | Gen tok/s 128K | First token at 512 |
|---|---|---|---|---|---|---|
| MLX, official NVFP4/MXFP8 (19.53 GB) | mlx-lm 0.32.3.dev28 | 31.77 | 31.12 | 27.38 | 17.68 (single run) | 0.555 s |
| GGUF Q4_K_M (17.48 GB, community) | llama.cpp d7cb78c91 | 34.54 | 33.30 | 29.23 | not run | 0.97 s (derived) |

Prompt processing at 512 / 32K: MLX 924 / 897 tok/s, llama.cpp 527 / 259 tok/s. MLX peak memory at 512: 20.96 GB. Values are medians of 3 runs, except 64K and 128K (single runs).

Base-model completion checks: 18/20 few-shot math, 10/10 code completion, 8/8 factual, 5/5 needle recall at 16K (both builds) and at 32K (MLX only). See the sections below for the one MLX code-scoring quirk.

Measured Friday Dec 11, 2026, 4:23 PM to 5:06 PM PT, on Pratik's 64GB M5 Pro Mac mini (macOS 27.2.1, on AC power, no thermal warnings). A background app was paused at Pratik's request for the whole run and restored afterwards. Nothing was deleted during the run.

## Model

- thinkingmachines/Inkling-2-Mini-Base, released Dec 11, 2026, Apache 2.0. Pretrained **base** model (not chat-tuned, no thinking mode). Multimodal (text + image in), but only text was tested.
- 26.4B total / 5.4B active parameters. 24 layers; the middle 12 layers run 3 times with shared weights (48 layer applications per token). MoE: 8 of 128 experts per token. Hybrid local/global attention (sliding window 1024 on local layers). Trained up to 512K context.
- The lab publishes no standalone benchmark suite for the base checkpoint, so there is no lab claim to compare against.

## Builds tested

| Build | Source | Size | Engine |
|---|---|---|---|
| Official mixed NVFP4/MXFP8 checkpoint | thinkingmachines/Inkling-2-Mini-Base | 19.53 GB | MLX via mlx-lm (inkling2_loop support, loads the official NVFP4/MXFP8 weights natively) |
| Q4_K_M GGUF | lyraaaa/Inkling-2-Mini-Base-Q4_K_M-GGUF (community; unpacked from the official NVFP4/MXFP8 to BF16, then quantized) | 17.48 GB | llama.cpp |

No MLX quant of the Base model existed on Hugging Face at the time of the run. The Q8_0 GGUF (27.82 GB) was not downloaded because only about 7 GB of disk was free after these two downloads.

Versions: mlx 0.32.4, mlx-lm 0.32.3.dev28+ge2b5bbd3b (the Inkling build in ~/launch-benchmarks/inkling-mlx-2026-11-24/.venv; the shared ~/launch-benchmarks/.venv has mlx-lm 0.32.2, which does not include inkling2_loop). llama.cpp commit d7cb78c91 (build 12587, the Inkling build in inkling-2-mini-2026-11-20/llama.cpp-pr32694). The main ~/launch-benchmarks/llama.cpp checkout (eb7818c) is older and has no inkling2_loop support.

## Method

- Raw completion, no chat template. Greedy (temperature 0), seed 42 on llama.cpp.
- 256 generated tokens per speed run. MLX: EOS was banned so every run generated exactly 256 tokens (verified). 1 discarded warmup + 3 timed runs, median reported. 64K and 128K are single runs.
- MLX prompt is the fixed suite v1 filler text, tokenized to exactly the target length.
- llama-bench: prompt processing `-p 512,4096,16384,32768 -n 0`; generation `-p 0 -n 256 -d 512,4096,16384,32768` (256 tokens generated with that many tokens already in context). llama-bench does not report time to first token, so the llama.cpp TTFT below is derived as context / prompt tok/s.

Commands (from ~/launch-benchmarks/inkling-2-mini-base-2026-12-11):

    caffeinate -i ~/launch-benchmarks/inkling-mlx-2026-11-24/.venv/bin/python scripts/mlx_bench.py
    /usr/bin/time -l ~/launch-benchmarks/inkling-2-mini-2026-11-20/llama.cpp-pr32694/build/bin/llama-bench -m models/Inkling-2-Mini-Base-Q4_K_M.gguf -ngl 99 -fa 1 -r 3 -o json -p 512,4096,16384,32768 -n 0
    /usr/bin/time -l ~/launch-benchmarks/inkling-2-mini-2026-11-20/llama.cpp-pr32694/build/bin/llama-bench -m models/Inkling-2-Mini-Base-Q4_K_M.gguf -ngl 99 -fa 1 -r 3 -o json -p 0 -n 256 -d 512,4096,16384,32768
    ~/launch-benchmarks/inkling-2-mini-2026-11-20/llama.cpp-pr32694/build/bin/llama-server -m models/Inkling-2-Mini-Base-Q4_K_M.gguf --host 127.0.0.1 --port 18791 -c 20480 -ngl 99 --flash-attn on --no-jinja --temp 0 --seed 42
    ~/launch-benchmarks/inkling-mlx-2026-11-24/.venv/bin/python scripts/quality.py mlx 16384,32768
    LPORT=18791 ~/launch-benchmarks/inkling-mlx-2026-11-24/.venv/bin/python scripts/quality.py gguf 16384

## Charts

![Generation speed](img/2026-12-11-inkling-2-mini-base-generation-speed.png)

![Prompt speed](img/2026-12-11-inkling-2-mini-base-prompt-speed.png)

![Completion sanity checks](img/2026-12-11-inkling-2-mini-base-completion-sanity-checks.png)

## Speed

MLX, official NVFP4/MXFP8 (median of 3; 64K/128K single run):

| Context | Prompt tok/s | Gen tok/s | TTFT s | MLX peak memory GB | Gen runs | Gen spread |
|---|---:|---:|---:|---:|---|---:|
| 512 | 924.1 | 31.77 | 0.555 | 20.96 | 31.69, 31.90, 31.77 | 0.7% |
| 4K | 1073.6 | 31.12 | 3.816 | 22.92 | 31.12, 31.07, 31.13 | 0.2% |
| 16K | 998.9 | 29.57 | 16.405 | 23.26 | 29.46, 29.57, 29.60 | 0.5% |
| 32K | 896.7 | 27.38 | 36.546 | 23.79 | 27.26, 27.38, 27.39 | 0.5% |
| 64K (single) | 716.4 | 23.39 | 91.485 | 24.92 | 23.39 | n/a |
| 128K (single) | 509.5 | 17.68 | 257.245 | 27.26 | 17.68 | n/a |

MLX process RSS peak stayed about 20.3 GB at every length (ps sampling); the MLX allocator peak above is the better memory figure.

llama.cpp, Q4_K_M GGUF (median of 3):

| Context | Prompt tok/s | Gen tok/s | TTFT s (derived) | Gen runs | Gen spread |
|---|---:|---:|---:|---|---:|
| 512 | 526.6 | 34.54 | 0.97 | 34.63, 34.62, 34.37 | 0.7% |
| 4K | 418.1 | 33.30 | 9.80 | 32.98, 33.47, 33.43 | 1.5% |
| 16K | 329.6 | 31.42 | 49.71 | 31.20, 31.53, 31.54 | 1.1% |
| 32K | 258.6 | 29.23 | 126.73 | 29.16, 29.26, 29.28 | 0.4% |

llama.cpp memory: llama-bench maximum resident set 19.8 GB (prompt run) and 21.6 GB (generation run); macOS "peak memory footprint" 2.6 GB and 4.2 GB because the GGUF is memory-mapped. llama-server for the sanity checks peaked at about 23.5 GB RSS (-c 20480). Memory meters differ between engines and should not be compared directly.

Takeaway: llama.cpp Q4_K_M generates slightly faster (about 6 to 9%), MLX reads prompts about 1.8x to 3.5x faster, so MLX starts answering much sooner on long prompts. The two builds differ in quantization, so this is not a pure engine comparison.

## Effective bandwidth (estimate)

Geometry estimate, not a hardware counter. Same method as the Nov 24 Inkling runs: weights touched per token from the 26.4B total / 3.4B one-pass active split, core layers 6 to 17 counted 3 times, 8 of 128 experts, embeddings and output head counted once; KV cache 8 full-attention visits + 40 windowed visits, 8 KV heads, 128 dim, 2-byte elements. Chip peak 307 GB/s (Apple Mac mini specs).

| Context | MLX bytes/token | MLX GB/s | MLX % of 307 | llama.cpp bytes/token | llama.cpp GB/s | llama.cpp % of 307 |
|---|---:|---:|---:|---:|---:|---:|
| 512 | 4.76 B | 151.2 | 49.3% | 4.27 B | 147.6 | 48.1% |
| 4K | 4.96 B | 154.4 | 50.3% | 4.47 B | 148.9 | 48.5% |
| 16K | 5.36 B | 158.6 | 51.7% | 4.88 B | 153.2 | 49.9% |
| 32K | 5.90 B | 161.6 | 52.6% | 5.41 B | 158.2 | 51.5% |
| 64K | 6.98 B | 163.1 | 53.1% | | | |
| 128K | 9.12 B | 161.3 | 52.5% | | | |

Both engines sit near half of the estimated bandwidth ceiling, similar to each other.

## Base-model completion sanity checks

Raw completions, greedy, no chat template. These check that the builds are not broken or garbled; a base model is not graded on chat instruction following.

| Check | MLX official | llama.cpp Q4_K_M |
|---|---|---|
| Few-shot math (3 worked examples, then the 20 suite problems) | 18/20 | 18/20 |
| Code completion (10 suite functions, signature + docstring given) | 10/10 after fix (1/10 as saved) | 10/10 |
| Factual completion (8 prompts) | 8/8 | 8/8 |
| Needle recall at 16K (5 depths) | 5/5 | 5/5 |
| Needle recall at 32K (5 depths) | 5/5 | not run (server context 20480) |

- Math misses are the same two on both builds and are real model mistakes, not garbling: 2^20 mod 7 answered 1 (correct 4), and the clock-hands angle at 3:30 answered 45 (correct 75).
- MLX code quirk: every MLX code completion starts with 3 spaces instead of 4 on its first line, while later lines use normal 4-space indents. llama.cpp outputs the correct 4 spaces. This is a leading-whitespace drop in the MLX detokenizer output, not a model failure: restoring the one missing space and rerunning the unit tests gives 10/10 (code_rescore.json in the dataset). The free continuation "def quicksort(arr):" shows the same 3-space first line and is otherwise a correct quicksort.
- Free continuations are fluent and on topic, e.g. "The first thing to understand about the Fourier transform is that it is a mathematical tool that allows us to decompose a signal into its constituent frequencies."

## Compared with earlier Inkling 2 Mini (instruct) runs

- Instruct, stock mlx-vlm on the official NVFP4 weights, background app paused (mlx-dspark follow-up): 27.12 / 26.47 / 25.19 / 23.36 tok/s at 512 / 4K / 16K / 32K. Base on MLX here: 31.77 / 31.12 / 29.57 / 27.38. Base is about 15 to 17% faster, but the engines differ (mlx-lm vs mlx-vlm) and the checkpoints differ, so treat this as a rough comparison.
- Instruct, llama.cpp IQ4_NL (Nov 20, background app paused): 29.95 / 28.42 / 26.74 / 24.97 tok/s. Base Q4_K_M here: 34.54 / 33.30 / 31.42 / 29.23. Different GGUF quant (IQ4_NL vs Q4_K_M), different llama.cpp build, different checkpoint.

## Caveats

- Different quantizations across the two engines.
- llama.cpp TTFT is derived, not measured.
- 64K and 128K are single runs, MLX only.
- Bandwidth figures are geometry estimates.
- Disk was tight: 41 GB free before downloads, about 8.4 GB free after. Q8_0 GGUF (27.8 GB) and any MLX 8-bit conversion were skipped for disk space. Nothing was deleted.

## Files

- raw/: mlx_perf.json, mlx_env.json, llama_bench_pp.json, llama_bench_tg.json (+ .err with memory), quality_mlx.json, quality_gguf.json, summaries, code_rescore.json, summary_computed.json, llama-server logs
- scripts/: mlx_bench.py, quality.py, run_all.sh, charts.py
- charts/: 01-generation-speed.png, 02-prompt-speed.png, 03-completion-sanity-checks.png

## Credit

Credit to Thinking Machines Lab for Inkling 2 Mini Base, to lyraaaa for the Q4_K_M GGUF, and to the MLX and llama.cpp teams. Measurements: CC BY 4.0, attribution Pratik Gandhi.
