# 2026-12-15: NVIDIA Nemotron 3.5 Decision 8B on my 64GB M5 Pro Mac mini

NVIDIA released Nemotron 3.5 Decision 8B this morning (announced 9:03 AM PT). I converted the BF16 checkpoint to MLX myself at BF16, 8-bit and 4-bit and measured it on my Mac mini the same day.

## What I tested

NVIDIA Nemotron 3.5 Decision 8B is a **decision model**: 8.49B dense parameters (Ministral 3 architecture with fully bidirectional attention), 128K context. It reads a `state` and a question and returns option probabilities from one forward pass. It generates no text, so there is no generation tokens per second. The speed numbers below are the time to read a request and produce the decision (the equivalent of prompt processing / time to first token), and the number of decisions per second.

- Source: nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16 (revision 23d5cfcfa6df559b92b1d4be81c7d980055f829e), released by NVIDIA on December 15, 2026 under OpenMDW-1.1
- Hardware: Apple M5 Pro Mac mini, 64GB, macOS 27.2.1, on AC power
- Runtime: MLX 0.32.4 and mlx-lm 0.32.2 (Python 3.12.15). Reference runtime: PyTorch 2.15.0 on MPS with transformers 5.27.1
- Builds: my own mlx-lm conversions at BF16, 8-bit (8.5 bits per weight) and 4-bit (4.5 bits per weight, group size 64). No community quants. The architecture is supported natively by mlx-lm's `ministral3` model, so the conversion needed no port. What mlx-lm does not provide is the bidirectional decision read, so I wrote a small runner that calls the mlx-lm layers with no attention mask and reads the label token logits at the readout position, following NVIDIA's `decision_utils.py`.
- Settings: one question per read (NVIDIA's default "accuracy" layout, `state_sees_own_question`), temperature 1.0 on option logits, no thinking mode exists. Tokenization is excluded from timings.
- Protocol: 1 discarded warmup, then 3 timed runs per context length, median reported. Peak memory is MLX's reported peak (weights plus activations), not whole-process memory.
- A background app was paused at my request during this session. My first 8-bit run overlapped with a busy browser process, so I reran it. The two runs differed by up to 9% on short reads (512 and 4K tokens) and by under 1% at 16K and 32K. The tables use the clean rerun.

## Results

| Build | Size on disk | Bits/weight | 512 tok: latency / tok/s / peak GB | 4,105 tok: latency / tok/s / peak GB | 16,417 tok: latency / tok/s / peak GB | 32,666 tok: latency / tok/s / peak GB |
|---|---|---|---|---|---|---|
| MLX BF16 | 16.98 GB | 15.999 | 0.31 s / 1,650 / 17.3 | 2.81 s / 1,461 / 18.4 | 16.12 s / 1,018 / 19.1 | 46.26 s / 706 / 21.1 |
| MLX 8-bit | 9.02 GB | 8.5 | 0.31 s / 1,629 / 9.4 | 2.84 s / 1,445 / 10.0 | 17.33 s / 948 / 11.1 | 48.11 s / 679 / 13.2 |
| MLX 4-bit | 4.78 GB | 4.5 | 0.32 s / 1,611 / 5.4 | 2.93 s / 1,399 / 5.8 | 16.61 s / 989 / 6.9 | 46.95 s / 696 / 8.9 |
| PyTorch MPS BF16 (NVIDIA code) | 16.98 GB | 16 | 0.38 s / 1,353 / n.a. | 3.58 s / 1,147 / n.a. | not run | not run |

Speed is similar across precisions because reading a request is compute-bound, not memory-bound: quantizing shrinks memory by about 3x without making the read faster, and 8-bit is slightly slower than BF16 (extra dequantization work). Sustained 30 run check at 512 tokens:

| Build | median ms | p90 ms | decisions/s (median) |
|---|---|---|---|
| MLX BF16 | 318 | 322 | 3.15 |
| MLX 8-bit | 359 | 360 | 2.79 |
| MLX 4-bit | 320 | 327 | 3.13 |

The 8-bit build slows from 0.314 s in its first 3 runs to about 0.36 s over 30 runs at 512 tokens, while BF16 and 4-bit stay flat. I did not chase down why.

Estimated compute from model geometry (not a hardware counter): about 25 TFLOPS BF16 at both 512 and 4K tokens. Memory bandwidth utilization is not applicable because this model does no token-by-token decode.

## Quality sanity check (not a benchmark)

36 fixed decisions: 30 short ones (12 yes/no, 12 choice including model routing and tool selection, 6 rubric scores) and 6 needle questions (a vault code hidden at 10%, 50% and 90% depth of roughly 4K and 16K token logs). Expected answers are my own; one item (an export button that takes about a minute, which I marked as medium urgency) is genuinely ambiguous and every build, including the PyTorch reference, calls it low.

| Build | Accuracy on 30 short decisions | Needles (4K and 16K logs) | Same answer as PyTorch reference | Largest probability difference vs reference | Mean probability on the expected option |
|---|---|---|---|---|---|
| PyTorch MPS BF16 (NVIDIA code) | 29/30 | 6/6 | reference | reference | 0.972 |
| MLX BF16 | 29/30 | 6/6 | 36/36 | 0.0011 | 0.972 |
| MLX 8-bit | 29/30 | 6/6 | 36/36 | 0.0138 | 0.973 |
| MLX 4-bit | 29/30 | 6/6 | 36/36 | 0.1890 | 0.974 |

## Charts

![Reading speed by context length](img/2026-12-15-nvidia-nemotron-3.5-decision-8b-reading_speed.png)

![Peak memory](img/2026-12-15-nvidia-nemotron-3.5-decision-8b-memory.png)

![MLX vs PyTorch MPS](img/2026-12-15-nvidia-nemotron-3.5-decision-8b-mlx_vs_pytorch.png)

## Apples to apples notes

- NVIDIA's published scores (Artificial Analysis Decision Index 66, Hugging Face Decision Index 56.53 full / 70.61 public) were measured on the NVFP4 checkpoint in throughput mode on NVIDIA GPUs. I ran neither the NVFP4 checkpoint nor throughput mode, and I did not run any of the Decision Index tasks, so there is nothing here to compare with those numbers.
- PyTorch MPS vs MLX is a runtime comparison on the same Mac and same BF16 weights, but PyTorch only ran to 4K tokens (long reads would need much more attention memory on MPS) and used its default attention path.
- Throughput mode (several questions sharing one read) was not tested.
- The fixtures, prompts and runner are my own suite "decision-v1" and are not comparable with the text suite results of other models.
- Context lengths are token counts after NVIDIA's decision template; the 32K read is 32,666 tokens.

## Exact commands

```bash
# environment (Mac mini): ~/launch-benchmarks/.venv has mlx 0.32.4, mlx-lm 0.32.2; refenv has transformers 5.27.1 + torch 2.15.0
hf download nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16 --local-dir src
python -m mlx_lm convert --hf-path src --mlx-path NVIDIA-Nemotron-3.5-Decision-8B-mlx-bf16 --dtype bfloat16
python -m mlx_lm convert --hf-path src --mlx-path NVIDIA-Nemotron-3.5-Decision-8B-mlx-8bit -q --q-bits 8 --q-group-size 64 --dtype bfloat16
python -m mlx_lm convert --hf-path src --mlx-path NVIDIA-Nemotron-3.5-Decision-8B-mlx-4bit -q --q-bits 4 --q-group-size 64 --dtype bfloat16
refenv/bin/python suite/prep_fixtures.py                       # builds fixtures_v1.json with NVIDIA's own decision_utils tokenization
refenv/bin/python suite/torch_ref.py                           # PyTorch MPS BF16 reference (NVIDIA modeling code, trust_remote_code)
python suite/mlx_decide.py NVIDIA-Nemotron-3.5-Decision-8B-mlx-<bf16|8bit|4bit> NVIDIA-Nemotron-3.5-Decision-8B <bf16|8bit|4bit> all
```

## Links

- Dataset (data, scripts, charts): https://huggingface.co/datasets/pratikgx/nemotron-3.5-decision-8b-m5-pro-mac-mini-bench
- MLX 4-bit: https://huggingface.co/pratikgx/NVIDIA-Nemotron-3.5-Decision-8B-mlx-4bit
- MLX 8-bit: https://huggingface.co/pratikgx/NVIDIA-Nemotron-3.5-Decision-8B-mlx-8bit
- MLX BF16: https://huggingface.co/pratikgx/NVIDIA-Nemotron-3.5-Decision-8B-mlx-bf16
- Original model: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16

