# 2026-12-31: General Reasoning's Relic-Y2K-20B on my 64GB M5 Pro Mac mini and my 128GB M5 Max MacBook Pro

**Headline:** Relic-Y2K-20B-Base, a 20B model trained only on text written before 2000, writes at 22.65 tok/s in 4-bit on my 64GB M5 Pro Mac mini using 12.71 GB of memory, and at 34.86 tok/s on my 128GB M5 Max MacBook Pro. Full bf16 runs at 12.98 tok/s on the M5 Max in 42.24 GB. Stock MLX loads it as plain Qwen3 and gets it wrong, so I wrote a small fix that matches the lab's own code on 99.2% of next tokens in bf16.

Relic-Y2K is by [General Reasoning](https://gr.inc), released under Apache 2.0. All credit goes to them. This is an independent measurement.

- Base: https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Base
- Pheno (131K context): https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Pheno
- Announcement: https://gr.inc/releases/relic

## Writing speed


Median of 3 timed runs after 1 warmup, temperature 0, 256 tokens generated. Both Macs plugged in.

| Mac | Build | 512-token prompt | 2K prompt | 3.5K prompt | Peak memory |
|---|---|---:|---:|---:|---:|
| M5 Pro Mac mini, 64 GB | 4-bit (4.5 bits per weight) | 22.65 tok/s | 22.36 tok/s | 22.24 tok/s | 12.71 GB |
| M5 Pro Mac mini, 64 GB | 8-bit (8.5 bits per weight) | 12.83 tok/s | 12.74 tok/s | 12.71 tok/s | 22.85 GB |
| M5 Max MacBook Pro, 128 GB | 4-bit (4.5 bits per weight) | 34.86 tok/s | 34.58 tok/s | 34.07 tok/s | 12.71 GB |
| M5 Max MacBook Pro, 128 GB | 8-bit (8.5 bits per weight) | 20.54 tok/s | 19.38 tok/s | 19.76 tok/s | 22.85 GB |
| M5 Max MacBook Pro, 128 GB | bf16 (16 bits per weight) | 12.98 tok/s | 12.76 tok/s | 12.52 tok/s | 42.24 GB |

Peak memory is MLX's reported peak at the 3.5K prompt. Prompt speed and time to first token for every row are in [table.md](https://huggingface.co/datasets/pratikgx/relic-y2k-20b-mac-benchmarks/blob/main/table.md) and [results.csv](https://huggingface.co/datasets/pratikgx/relic-y2k-20b-mac-benchmarks/blob/main/results.csv).

### Relic-Y2K-20B-Pheno, 4-bit (4.5 bits per weight)

| Mac | 512 prompt | 8K prompt | 32K prompt | Time to first token at 32K | Peak memory at 32K |
|---|---:|---:|---:|---:|---:|
| M5 Pro Mac mini | 22.80 tok/s | 21.90 tok/s | 19.96 tok/s | 62.27 s | 14.17 GB |
| M5 Max MacBook Pro | 39.26 tok/s | 34.67 tok/s | 31.37 tok/s | 38.39 s | 14.17 GB |

## Does the output match the lab's own code?

I ran General Reasoning's bundled `modeling_relic.py` in transformers 5.27.1 with PyTorch 2.16.0 (bf16, MPS) as the reference, on a 1,800-token prompt, longer than the 1,024-token window.

| Build | Same next token as the reference | Same 48-token greedy continuation |
|---|---:|---|
| MLX bf16 with the fix | 99.2% | yes, identical |
| MLX 8-bit with the fix | 99.1% | yes, identical |
| MLX 4-bit with the fix | 89.6% | no, differs after a few words, still coherent |
| Stock mlx-lm (plain Qwen3), bf16 | 60.0% | no, loops "Relic-Y2K-20B-20B-20B..." |
| Stock mlx-lm (plain Qwen3), 4-bit | 59.8% | no |

No BOS token was added, as the model card asks. MLX and the reference used the same tokenizer file.

## The Dow test

General Reasoning's announcement cuts a news report about Lehman Brothers' failure at "The Dow Jones Industrial Average fell by approximately" and samples what the model says. They report a median of 140 points, against the real drop of 504 points.

| Build | Temp 0 | Temp 0.7 median (answers in points) | Temp 1 median (answers in points) | Temp 1 answers at 500 or more |
|---|---:|---:|---:|---:|
| 4-bit | 100 | 200 (9 of 10) | 150 (92 of 100) | 9.8% |
| 8-bit | 100 | 180 (9 of 10) | 169.5 (92 of 100) | 4.3% |
| bf16 | 100 | 150 (9 of 10) | 200 (83 of 100) | 9.6% |
| General Reasoning, reported | | | 140 (1,782 of 2,000) | about 3% |

Caveats:
- The lab's exact cut prompt is not published. I rebuilt it from the Voice of America report the lab published on its page (public domain). I removed the one sentence that says the Dow "lost more than 500 points" and cut after the paragraph ending "will slow economic activity worldwide." The prompt is in [scripts/dow_prompt.txt](https://huggingface.co/datasets/pratikgx/relic-y2k-20b-mac-benchmarks/blob/main/scripts/dow_prompt.txt).
- 100 samples at temperature 1 here, against the lab's 2,000. 12 new tokens per sample here, 8 for the lab. The 4-bit and 8-bit answers were identical on both Macs with the same seed.
- Answers given in percent or with no number were left out of the medians, as the lab did.

## Small base-model checks (greedy)

The same on 4-bit, 8-bit and bf16: facts 6 of 6, arithmetic 5 of 5, Python code 0 of 4. The code answers look like old Python with wrong logic, which fits the lab's own low code scores. These are checks on text continuation, not chat scores.

## Use the fix

```python
import json
from mlx_lm import load, generate
import relic_mlx  # from this dataset

path = "path/to/Relic-Y2K-20B-Base-4bit"  # an MLX conversion made with mlx_lm.convert
model, tok = load(path)
relic_mlx.patch(model, json.load(open(f"{path}/config.json")))
print(generate(model, tok, prompt="LONDON, Dec 31 (Reuters) - As midnight approached,", max_tokens=100))
```

The patch gives the four sliding-window layers out of every five a 1,024-token window with a rotating cache and RoPE base 10,000. The full-attention layers keep RoPE base 1,000,000. Keep Base prompts within 4,096 tokens.

## Setup

- M5 Pro Mac mini: 64 GB unified memory, macOS 27.3.1
- M5 Max MacBook Pro: 128 GB unified memory, macOS 27.3.1
- Runtime: MLX 0.32.4, mlx-lm 0.32.2, plus relic_mlx.py
- Builds: affine quantization with group size 64. The MacBook Pro used `mlx_lm.convert -q --q-bits 4` (and 8). The Mac mini, short on disk, quantized the same way one weight file at a time ([scripts/stream_quant.py](https://huggingface.co/datasets/pratikgx/relic-y2k-20b-mac-benchmarks/blob/main/scripts/stream_quant.py)). Both gave identical outputs.
- Settings: temperature 0, no BOS token, 256 tokens generated, prefill step 2,048, 1 warmup then 3 timed runs, median reported
- Speed prompts: text from General Reasoning's announcement page, cut to exact token counts (repeated for Pheno's 32K). That text is not included here; `scripts/bench.py` expects it as `long_text.txt`.
- Example command: `python scripts/bench.py models/Relic-Y2K-20B-Base-4bit mini_base_4bit --out runs`

### Battery runs

The MacBook Pro's first Base runs were on battery. I reran all three speed tests plugged in, and the tables above use the plugged-in numbers. The battery runs were similar or slightly faster: 4-bit 38.12 / 37.06 / 35.09 tok/s, 8-bit 22.44 / 20.93 / 19.39, bf16 12.48 / 11.69 / 11.96 at 512 / 2K / 3.5K. The Mac mini was plugged in for every run, and the Pheno runs on both Macs were plugged in. Battery results are in `raw/max_base_*.json`; plugged-in reruns are in `raw/max_base_*_ac.json`.


## Charts

![Writing speed](img/2026-12-31-relic-y2k-20b-m5-pro-m5-max-chart1_generation_speed.png)

![Peak memory](img/2026-12-31-relic-y2k-20b-m5-pro-m5-max-chart2_peak_memory.png)

![Dow guesses vs 504](img/2026-12-31-relic-y2k-20b-m5-pro-m5-max-chart3_dow_vs_504.png)

## Links

- Dataset (data, raw runs, the fix, scripts, charts): https://huggingface.co/datasets/pratikgx/relic-y2k-20b-mac-benchmarks
- MLX 4-bit model (4.5 bits per weight): https://huggingface.co/pratikgx/Relic-Y2K-20B-Base-MLX-4bit
- MLX 8-bit model (8.5 bits per weight): https://huggingface.co/pratikgx/Relic-Y2K-20B-Base-MLX-8bit
- Results: [results/2026-12-31-relic-y2k-20b-m5-pro-m5-max.csv](../results/2026-12-31-relic-y2k-20b-m5-pro-m5-max.csv)

Credit to General Reasoning for Relic-Y2K. Measurements: CC BY 4.0, attribution Pratik Gandhi.
