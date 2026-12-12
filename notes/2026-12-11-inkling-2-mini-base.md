# Inkling 2 Mini Base on a 64GB M5 Pro Mac mini

Date: 11 December 2026 (America/Vancouver). Run 1 4:23 PM to 5:06 PM PT, run 2 6:00 PM to 6:36 PM PT.

Local bench of [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) (26.4B total / 5.4B active looped MoE, Apache 2.0, 512K context, pretrained base model) on my 64GB M5 Pro Mac mini: the official mixed NVFP4/MXFP8 weights in MLX, two MLX conversions (4-bit and 8-bit, made locally with mlx_lm.convert, not uploaded), and the community Q4_K_M GGUF in llama.cpp. A background app was paused at Pratik's request for both runs and resumed afterwards.

The public dataset is [pratikgx/inkling-2-mini-base-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/inkling-2-mini-base-m5-pro-mac-mini-bench) ([hf.co short link](https://hf.co/datasets/pratikgx/inkling-2-mini-base-m5-pro-mac-mini-bench)). The summary numbers are also in [results/2026-12-11-inkling-2-mini-base.csv](../results/2026-12-11-inkling-2-mini-base.csv) and [results/2026-12-11-inkling-2-mini-base.json](../results/2026-12-11-inkling-2-mini-base.json).

## Headline

| Arm | Size | Gen tok/s 512 | Gen tok/s 4K | Gen tok/s 32K | Gen tok/s 128K | First token at 512 |
|---|---|---|---|---|---|---|
| MLX 4-bit, converted (NVFP4 experts + 4-bit affine rest) | 17.31 GB | 39.39 | 38.02 | 32.72 | 20.44 (single run) | 0.552 s |
| MLX 8-bit, converted (NVFP4 experts + 8-bit affine rest) | 18.09 GB | 36.94 | 35.88 | 31.18 | 19.69 (single run) | 0.558 s |
| GGUF Q4_K_M, community, llama.cpp d7cb78c91 | 17.48 GB | 34.54 | 33.30 | 29.23 | not run | 0.97 s (derived) |
| MLX, official NVFP4/MXFP8 weights | 19.53 GB | 31.77 | 31.12 | 27.38 | 17.68 (single run) | 0.555 s |

MLX runs use mlx-lm 0.32.3.dev28 and mlx 0.32.4. Values are medians of 3 runs, except 64K and 128K (single runs). Prompt processing at 512 / 32K: MLX builds 919 to 928 / 889 to 897 tok/s, llama.cpp 527 / 259 tok/s. MLX peak memory at 512: 18.77 GB (4-bit), 19.55 GB (8-bit), 20.96 GB (official).

The "8-bit" build is not an 8-bit model: the official checkpoint's experts are already NVFP4, and mlx_lm.convert keeps them, so only the non-expert layers are 8-bit. Details below.

Base-model completion checks: 18/20 few-shot math, 10/10 code completion, 8/8 factual, 5/5 needle recall at 16K and 32K on every build (llama.cpp at 16K only). See the sections below for the one MLX code-scoring quirk.

Measured Friday Dec 11, 2026 on Pratik's 64GB M5 Pro Mac mini (macOS 27.2.1, on AC power, no thermal warnings). Run 1 (official weights in MLX, Q4_K_M GGUF in llama.cpp): 4:23 PM to 5:06 PM PT. Run 2 (MLX 4-bit and 8-bit conversions): 6:00 PM to 6:36 PM PT. A background app was paused at Pratik's request for both runs and restored afterwards. Nothing was deleted during the runs.

## Model

- thinkingmachines/Inkling-2-Mini-Base, released Dec 11, 2026, Apache 2.0. Pretrained **base** model (not chat-tuned, no thinking mode). Multimodal (text + image in), but only text was tested.
- 26.4B total / 5.4B active parameters. 24 layers; the middle 12 layers run 3 times with shared weights (48 layer applications per token). MoE: 8 of 128 experts per token. Hybrid local/global attention (sliding window 1024 on local layers). Trained up to 512K context.
- The lab publishes no standalone benchmark suite for the base checkpoint, so there is no lab claim to compare against.

## Builds tested

| Build | Source | Size | Bits per weight | Engine |
|---|---|---|---|---|
| Official mixed NVFP4/MXFP8 checkpoint | thinkingmachines/Inkling-2-Mini-Base | 19.53 GB | about 5.9 (file bytes / 26.4B params) | MLX via mlx-lm (loads the official weights natively) |
| MLX 4-bit (converted here) | mlx_lm.convert -q --q-bits 4 --q-group-size 64 from the official weights | 17.31 GB | 5.247 (reported by mlx-lm) | MLX via mlx-lm |
| MLX 8-bit (converted here) | mlx_lm.convert -q --q-bits 8 --q-group-size 64 from the official weights | 18.09 GB | 5.485 (reported by mlx-lm) | MLX via mlx-lm |
| Q4_K_M GGUF | lyraaaa/Inkling-2-Mini-Base-Q4_K_M-GGUF (community; unpacked from the official weights to BF16, then quantized) | 17.48 GB | about 5.3 (file bytes / 26.4B params) | llama.cpp |

### What the MLX "4-bit" and "8-bit" conversions really are

The official checkpoint already stores the expert weights (most of the model) in NVFP4. mlx_lm.convert keeps those experts as native NVFP4 (group 16) and only re-quantizes the other layers (attention projections and embeddings, 178 modules) with plain affine quantization at the requested bit width, group size 64. So:

- "MLX 4-bit" = NVFP4 experts + 4-bit affine everything else.
- "MLX 8-bit" = NVFP4 experts + 8-bit affine everything else. It is not an 8-bit model: the experts are still 4-bit. That is why it is only 0.8 GB larger than the 4-bit build, and why it is smaller than the official 19.53 GB checkpoint.

Both conversions took about 5 seconds (peak 10.1 GB memory footprint), loaded fine, and a quick check ("The capital of France is") produced "Paris". They were not uploaded anywhere. No MLX quant of the Base model existed on Hugging Face at the time of the run. The Q8_0 GGUF (27.82 GB) was not run.

Versions: mlx 0.32.4, mlx-lm 0.32.3.dev28+ge2b5bbd3b (the Inkling build in ~/launch-benchmarks/inkling-mlx-2026-11-24/.venv; the shared ~/launch-benchmarks/.venv has mlx-lm 0.32.2, which does not include inkling2_loop). llama.cpp commit d7cb78c91 (build 12587, the Inkling build in inkling-2-mini-2026-11-20/llama.cpp-pr32694). The main ~/launch-benchmarks/llama.cpp checkout (eb7818c) is older and has no inkling2_loop support.

## Method

- Raw completion, no chat template. Greedy (temperature 0), seed 42 on llama.cpp.
- 256 generated tokens per speed run. MLX: EOS was banned so every run generated exactly 256 tokens (verified). 1 discarded warmup + 3 timed runs, median reported. 64K and 128K are single runs.
- MLX prompt is the fixed suite v1 filler text, tokenized to exactly the target length.
- llama-bench: prompt processing -p 512,4096,16384,32768 -n 0; generation -p 0 -n 256 -d 512,4096,16384,32768 (256 tokens generated with that many tokens already in context). llama-bench does not report time to first token, so the llama.cpp first-token figure is derived as context / prompt tok/s.

Commands (from ~/launch-benchmarks/inkling-2-mini-base-2026-12-11):

    caffeinate -i ~/launch-benchmarks/inkling-mlx-2026-11-24/.venv/bin/python scripts/mlx_bench.py
    ~/launch-benchmarks/inkling-mlx-2026-11-24/.venv/bin/mlx_lm.convert --hf-path models/Inkling-2-Mini-Base --mlx-path models/Inkling-2-Mini-Base-MLX-4bit -q --q-bits 4 --q-group-size 64
    ~/launch-benchmarks/inkling-mlx-2026-11-24/.venv/bin/mlx_lm.convert --hf-path models/Inkling-2-Mini-Base --mlx-path models/Inkling-2-Mini-Base-MLX-8bit -q --q-bits 8 --q-group-size 64
    BENCH_MODEL_DIR=Inkling-2-Mini-Base-MLX-4bit BENCH_TAG=mlx4bit caffeinate -i ~/launch-benchmarks/inkling-mlx-2026-11-24/.venv/bin/python scripts/mlx_bench.py   (same with 8bit)
    /usr/bin/time -l ~/launch-benchmarks/inkling-2-mini-2026-11-20/llama.cpp-pr32694/build/bin/llama-bench -m models/Inkling-2-Mini-Base-Q4_K_M.gguf -ngl 99 -fa 1 -r 3 -o json -p 512,4096,16384,32768 -n 0
    /usr/bin/time -l ~/launch-benchmarks/inkling-2-mini-2026-11-20/llama.cpp-pr32694/build/bin/llama-bench -m models/Inkling-2-Mini-Base-Q4_K_M.gguf -ngl 99 -fa 1 -r 3 -o json -p 0 -n 256 -d 512,4096,16384,32768
    ~/launch-benchmarks/inkling-2-mini-2026-11-20/llama.cpp-pr32694/build/bin/llama-server -m models/Inkling-2-Mini-Base-Q4_K_M.gguf --host 127.0.0.1 --port 18791 -c 20480 -ngl 99 --flash-attn on --no-jinja --temp 0 --seed 42
    ~/launch-benchmarks/inkling-mlx-2026-11-24/.venv/bin/python scripts/quality.py mlx 16384,32768     (BENCH_MODEL_DIR / BENCH_TAG for the converted builds)
    LPORT=18791 ~/launch-benchmarks/inkling-mlx-2026-11-24/.venv/bin/python scripts/quality.py gguf 16384

## Generation speed, tokens per second (median of 3; 64K and 128K single run)

| Context | Official NVFP4/MXFP8 | MLX 4-bit (converted) | MLX 8-bit (converted) | llama.cpp Q4_K_M |
|---|---:|---:|---:|---:|
| 512 | 31.77 | 39.39 | 36.94 | 34.54 |
| 4K | 31.12 | 38.02 | 35.88 | 33.30 |
| 16K | 29.57 | 35.93 | 34.01 | 31.42 |
| 32K | 27.38 | 32.72 | 31.18 | 29.23 |
| 64K (single) | 23.39 | 27.40 | 26.42 | not run |
| 128K (single) | 17.68 | 20.44 | 19.69 | not run |

The converted MLX 4-bit build generates about 16 to 24% faster than the official weights in MLX, and 12 to 14% faster than llama.cpp Q4_K_M up to 32K (39.39 vs 34.54 at 512 tokens). Prompt reading is the same on all three MLX builds (about 900 to 1100 tok/s up to 32K) and 1.8x to 3.5x faster than llama.cpp.

## Speed detail

### MLX, official NVFP4/MXFP8 (19.53 GB)

| Context | Prompt tok/s | Gen tok/s | First token | MLX peak GB | Gen runs | Gen spread |
|---|---:|---:|---:|---:|---|---:|
| 512 | 924.1 | 31.77 | 0.555 s | 20.96 | 31.69, 31.90, 31.77 | 0.7% |
| 4K | 1073.6 | 31.12 | 3.816 s | 22.92 | 31.12, 31.07, 31.13 | 0.2% |
| 16K | 998.9 | 29.57 | 16.405 s | 23.26 | 29.46, 29.57, 29.60 | 0.5% |
| 32K | 896.7 | 27.38 | 36.546 s | 23.79 | 27.26, 27.38, 27.39 | 0.5% |
| 64K (single) | 716.4 | 23.39 | 91.485 s | 24.92 | 23.39 | n/a |
| 128K (single) | 509.5 | 17.68 | 257.245 s | 27.26 | 17.68 | n/a |

### MLX 4-bit, converted (17.31 GB)

| Context | Prompt tok/s | Gen tok/s | First token | MLX peak GB | Gen runs | Gen spread |
|---|---:|---:|---:|---:|---|---:|
| 512 | 928.3 | 39.39 | 0.552 s | 18.77 | 39.39, 39.44, 39.37 | 0.2% |
| 4K | 1114.1 | 38.02 | 3.678 s | 20.66 | 38.02, 38.01, 38.03 | 0.1% |
| 16K | 990.1 | 35.93 | 16.550 s | 21.04 | 35.84, 35.95, 35.93 | 0.3% |
| 32K | 894.2 | 32.72 | 36.646 s | 21.58 | 32.67, 32.72, 32.74 | 0.2% |
| 64K (single) | 714.7 | 27.40 | 91.706 s | 22.67 | 27.40 | n/a |
| 128K (single) | 508.0 | 20.44 | 258.004 s | 25.01 | 20.44 | n/a |

### MLX 8-bit, converted (18.09 GB)

| Context | Prompt tok/s | Gen tok/s | First token | MLX peak GB | Gen runs | Gen spread |
|---|---:|---:|---:|---:|---|---:|
| 512 | 918.6 | 36.94 | 0.558 s | 19.55 | 36.95, 36.85, 36.94 | 0.3% |
| 4K | 1115.6 | 35.88 | 3.672 s | 21.45 | 35.90, 35.88, 35.87 | 0.1% |
| 16K | 980.4 | 34.01 | 16.715 s | 21.83 | 34.01, 33.96, 34.01 | 0.1% |
| 32K | 889.1 | 31.18 | 36.857 s | 22.36 | 31.18, 31.15, 31.21 | 0.2% |
| 64K (single) | 710.7 | 26.42 | 92.218 s | 23.45 | 26.42 | n/a |
| 128K (single) | 505.9 | 19.69 | 259.087 s | 25.79 | 19.69 | n/a |

MLX process RSS peak (ps sampling) was about 20.3 GB (official), 18.1 GB (4-bit) and 18.9 GB (8-bit) at every length; the MLX allocator peak above is the better memory figure.

### llama.cpp, Q4_K_M GGUF (median of 3)

| Context | Prompt tok/s | Gen tok/s | First token (derived) | Gen runs | Gen spread |
|---|---:|---:|---:|---|---:|
| 512 | 526.6 | 34.54 | 0.97 s | 34.63, 34.62, 34.37 | 0.7% |
| 4K | 418.1 | 33.30 | 9.80 s | 32.98, 33.47, 33.43 | 1.5% |
| 16K | 329.6 | 31.42 | 49.71 s | 31.20, 31.53, 31.54 | 1.1% |
| 32K | 258.6 | 29.23 | 126.73 s | 29.16, 29.26, 29.28 | 0.4% |

llama.cpp memory: llama-bench maximum resident set 19.8 GB (prompt run) and 21.6 GB (generation run); macOS "peak memory footprint" 2.6 GB and 4.2 GB because the GGUF is memory-mapped. llama-server for the sanity checks peaked at about 23.5 GB RSS (-c 20480). Memory meters differ between engines and should not be compared directly.

## Effective bandwidth (estimate)

Geometry estimate, not a hardware counter. Same method as the Nov 24 Inkling runs: weights touched per token from the 26.4B total / 3.4B one-pass active split, scaled to each build's file size, core layers 6 to 17 counted 3 times, 8 of 128 experts, embeddings and output head counted once; KV cache 8 full-attention visits + 40 windowed visits, 8 KV heads, 128 dim, 2-byte elements. Scaling by file size is approximate for the converted builds, since only the non-expert layers changed. Chip peak 307 GB/s (Apple Mac mini specs).

| Context | Official GB/s (%) | MLX 4-bit GB/s (%) | MLX 8-bit GB/s (%) | llama.cpp GB/s (%) |
|---|---:|---:|---:|---:|
| 512 | 151.2 (49.3%) | 166.7 (54.3%) | 163.2 (53.2%) | 147.6 (48.1%) |
| 4K | 154.4 (50.3%) | 168.5 (54.9%) | 165.8 (54.0%) | 148.9 (48.5%) |
| 16K | 158.6 (51.7%) | 173.8 (56.6%) | 170.8 (55.6%) | 153.2 (49.9%) |
| 32K | 161.6 (52.6%) | 175.8 (57.3%) | 173.4 (56.5%) | 158.2 (51.5%) |
| 64K (single) | 163.1 (53.1%) | 176.6 (57.5%) | 175.2 (57.1%) | n/a |
| 128K (single) | 161.3 (52.5%) | 175.6 (57.2%) | 172.9 (56.3%) | n/a |

All builds sit at roughly half to just under 60% of the estimated bandwidth ceiling.

## Base-model completion sanity checks

Raw completions, greedy, no chat template. These check that the builds are not broken or garbled; a base model is not graded on chat instruction following.

| Check | MLX official | MLX 4-bit | MLX 8-bit | llama.cpp Q4_K_M |
|---|---|---|---|---|
| Few-shot math (3 worked examples, then the 20 suite problems) | 18/20 | 18/20 | 18/20 | 18/20 |
| Code completion (10 suite functions, signature + docstring given) | 10/10 after fix (1/10 as saved) | 10/10 after fix (1/10 as saved) | 10/10 after fix (1/10 as saved) | 10/10 |
| Factual completion (8 prompts) | 8/8 | 8/8 | 8/8 | 8/8 |
| Needle recall at 16K (5 depths) | 5/5 | 5/5 | 5/5 | 5/5 |
| Needle recall at 32K (5 depths) | 5/5 | 5/5 | 5/5 | not run (server context 20480) |

- Math misses are the same two on every build and are real model mistakes, not garbling: 2^20 mod 7 answered 1 (correct 4), and the clock-hands angle at 3:30 answered 45 (correct 75).
- MLX code quirk: every MLX code completion starts with 3 spaces instead of 4 on its first line, while later lines use normal 4-space indents. llama.cpp outputs the correct 4 spaces. This is a leading-whitespace drop in the MLX detokenizer output, not a model failure: restoring the one missing space and rerunning the unit tests gives 10/10 on all three MLX builds (code_rescore.json in the dataset, scripts/rescore_code.py).
- Free continuations are fluent and on topic, e.g. "The first thing to understand about the Fourier transform is that it is a mathematical tool that allows us to decompose a signal into its constituent frequencies."
- The suite is small (43 items plus needles) and every build scored the same, so it can show that none is broken but cannot rank the quants.

## Compared with earlier Inkling 2 Mini (instruct) runs

- Instruct, stock mlx-vlm on the official NVFP4 weights, background app paused (mlx-dspark follow-up): 27.12 / 26.47 / 25.19 / 23.36 tok/s at 512 / 4K / 16K / 32K. Base on MLX official weights here: 31.77 / 31.12 / 29.57 / 27.38. Different engines (mlx-lm vs mlx-vlm) and different checkpoints, so treat this as a rough comparison.
- Instruct, llama.cpp IQ4_NL (Nov 20, background app paused): 29.95 / 28.42 / 26.74 / 24.97 tok/s. Base Q4_K_M here: 34.54 / 33.30 / 31.42 / 29.23. Different GGUF quant, different llama.cpp build, different checkpoint.

## Caveats

- Different quantizations across engines, so MLX vs llama.cpp is not a pure engine comparison.
- The "8-bit" MLX build still has 4-bit NVFP4 experts (see above). A true 8-bit-expert build was not made: mlx_lm.convert preserves the already-quantized experts.
- llama.cpp first-token time is derived, not measured. llama.cpp was not run at 64K or 128K.
- 64K and 128K are single runs, MLX only.
- Bandwidth figures are geometry estimates.
- The Q8_0 GGUF was not run.

## Files

- raw/: mlx_perf*.json, mlx_env*.json, llama_bench_pp.json, llama_bench_tg.json (+ .err with memory), quality_*.json and summaries, code_rescore.json, summary_computed.json, llama-server logs
- scripts/: mlx_bench.py, quality.py, run_all.sh, run_quant.sh, quick_check.py, compute_summary.py, rescore_code.py, charts.py, build_notes.py
- charts/: 01-generation-speed.png, 02-prompt-speed.png, 03-completion-sanity-checks.png

## Credit

Credit to Thinking Machines Lab for Inkling 2 Mini Base, to lyraaaa for the Q4_K_M GGUF, and to the MLX and llama.cpp teams. Measurements: CC BY 4.0, attribution Pratik Gandhi.
