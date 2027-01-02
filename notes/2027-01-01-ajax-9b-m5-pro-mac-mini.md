# 2027-01-01: PewDiePie's Ajax-9B on my 64GB M5 Pro Mac mini

**Headline:** Ajax-9B, PewDiePie's fine-tune of Qwen3.5-9B for agent and web search use, writes at 27.03 tok/s in his MLX "4-bit" build on my 64GB M5 Pro Mac mini, using 8.32 GB of memory. His MLX 8-bit build writes at 21.70 tok/s in 11.09 GB. On my 10 web-agent tasks, the "4-bit" build scored 9 of 10 and the 8-bit build 10 of 10, against 6 of 10 for stock Qwen3.5-9B at 4-bit.

Ajax-9B is by PewDiePie and released under Apache 2.0. It starts from Qwen3.5-9B with refusals removed, then adds a LoRA and GRPO fine-tune for his Odysseus app. All credit for the model goes to him. This is an independent measurement.

- Main model: https://huggingface.co/pewdsiepie/Ajax-9B
- MLX "4-bit" build (mixed precision): https://huggingface.co/pewdsiepie/Ajax-9B-MLX-4bit
- MLX 8-bit build: https://huggingface.co/pewdsiepie/Ajax-9B-MLX-8bit

## Speed and memory

Median of 3 timed runs after 1 warmup, thinking off, temperature 0, 256 tokens generated, Mac mini plugged in. Speed prompts are chat-formatted to exactly 512, 4,096, 16,384 and 32,768 tokens.

| Build | Prompt | Write tok/s | Read tok/s | First token (s) | Peak memory (GB) |
|---|---|---:|---:|---:|---:|
| Ajax-9B MLX "4-bit" (mixed) | 512 | 27.03 | 1117 | 0.458 | 8.32 |
| Ajax-9B MLX "4-bit" (mixed) | 4K | 26.30 | 1354 | 3.025 | 9.08 |
| Ajax-9B MLX "4-bit" (mixed) | 16K | 25.36 | 1298 | 12.627 | 9.48 |
| Ajax-9B MLX "4-bit" (mixed) | 32K | 24.07 | 1167 | 28.091 | 10.02 |
| Ajax-9B MLX 8-bit | 512 | 21.70 | 1036 | 0.494 | 11.09 |
| Ajax-9B MLX 8-bit | 4K | 21.37 | 1223 | 3.348 | 11.96 |
| Ajax-9B MLX 8-bit | 16K | 20.62 | 1123 | 14.591 | 12.36 |
| Ajax-9B MLX 8-bit | 32K | 19.98 | 1137 | 28.808 | 12.90 |
| Qwen3.5-9B MLX 8-bit stock | 512 | 31.03 | 1375 | 0.372 | 10.26 |
| Qwen3.5-9B MLX 8-bit stock | 4K | 31.05 | 1678 | 2.441 | 11.26 |
| Qwen3.5-9B MLX 8-bit stock | 16K | 29.37 | 1396 | 11.735 | 11.66 |
| Qwen3.5-9B MLX 8-bit stock | 32K | 28.05 | 1377 | 23.796 | 12.20 |
| Qwen3.5-9B MLX 4-bit stock | 512 | 56.24 | 1572 | 0.326 | 5.93 |
| Qwen3.5-9B MLX 4-bit stock | 4K | 55.11 | 1821 | 2.249 | 6.77 |
| Qwen3.5-9B MLX 4-bit stock | 16K | 50.24 | 1471 | 11.140 | 7.18 |
| Qwen3.5-9B MLX 4-bit stock | 32K | 46.48 | 1450 | 22.591 | 7.72 |

"Read" is how fast the model reads the prompt. "First token" is the wait before it starts writing. Peak memory is MLX's reported peak.

## Quality (same prompts for every build)

| Build | Tool calls | Web-agent | Instructions | Math | 32K needle |
|---|---|---|---|---|---|
| Ajax-9B MLX "4-bit" (mixed) | 5/5 | 9/10 | 9/10 | 10/10 | 5/5 |
| Ajax-9B MLX 8-bit | 5/5 | 10/10 | 9/10 | 10/10 | 5/5 |
| Qwen3.5-9B MLX 8-bit stock | 5/5 | 10/10 | 10/10 | 10/10 | 5/5 |
| Qwen3.5-9B MLX 4-bit stock | 5/5 | 6/10 | 9/10 | 10/10 | 5/5 |

In plain words:

- **Tool calls:** I gave the model one tool and a request, like "convert 250 US dollars to euros", and checked that it called the tool with the right details. All four builds got 5 of 5.
- **Web-agent:** 5 questions that need current information, where the right move is to search the web, plus 5 questions that come with search results, where the model has to answer from them and cite the source. The misses were all in the "should I search" half. Ajax-9B "4-bit" answered the Super Bowl question from memory instead of searching (4 of 5 searches). Stock Qwen3.5-9B 4-bit did that on 4 of the 5 search questions (1 of 5). Every build got all 5 questions with search results right.
- **Instructions, math and the 32K needle:** all four builds were close to perfect. The needle test hides a phrase in a prompt of about 32,700 tokens, and every build found it 5 of 5 times.

## Precision

- The Ajax "4-bit" build is mixed precision. It averages about 6.42 bits per weight over the whole file, and about 5.93 for the language model including embeddings. So it is not a plain 4-bit build, and comparing it with stock Qwen 4-bit is not apples to apples. The closest stock comparison is Qwen3.5-9B 8-bit, though that is still higher precision. This also explains why it is slower than stock Qwen 4-bit.
- The Ajax 8-bit build is about 8.86 bits per weight.
- Both Ajax builds come with a 0.35 GB adapter file that loads alongside the model. I applied it at load time, not merged into the weights.

## Setup

- Mac mini, Apple M5 Pro, 64 GB unified memory, macOS 27.3.1, plugged in
- MLX 0.32.4, mlx-lm 0.32.2
- Thinking off, temperature 0, 1 warmup then 3 timed runs, median reported, 256 tokens generated
- No other inference apps were running.
- Example command: `python scripts/bench_ajax.py models/Ajax-9B-MLX-4bit ajax_mlx4 --adapter models/Ajax-9B-MLX-4bit/ajax-adapter --out runs`

## What PewDiePie reports (not tested by me)

From the Ajax-9B model card: GAIA 54.7 (39.7 for base Qwen3.5-9B in Odysseus), BrowseComp 31.0, WideSearch item F1 51.3. I did not run these benchmarks. My checks above are small local tests.

## Caveats

- I ran the bare model, not inside the Odysseus app, and without Ajax-Router, his small tool picker. The model card says Ajax was trained for Odysseus tools, so this is not the full setup it was built for.
- The adapter is applied at load, which can cost some speed.
- The "4-bit" build is mixed precision.
- I did not use the optional MTP speed-up that the model card offers.
- The quality checks are small local sets, not official benchmarks.
- Mac mini only.

## Charts

![Generation speed](img/2027-01-01-ajax-9b-m5-pro-mac-mini-chart1_generation_speed.png)

![Tool and agent scores](img/2027-01-01-ajax-9b-m5-pro-mac-mini-chart2_tool_agent_scores.png)

![Peak memory](img/2027-01-01-ajax-9b-m5-pro-mac-mini-chart3_peak_memory.png)

## Links

- Dataset (data, raw runs, logs, scripts, charts): https://huggingface.co/datasets/pratikgx/ajax-9b-mac-mini-benchmarks
- Model: https://huggingface.co/pewdsiepie/Ajax-9B
- Results: [results/2027-01-01-ajax-9b-m5-pro-mac-mini.csv](../results/2027-01-01-ajax-9b-m5-pro-mac-mini.csv)

Credit to PewDiePie for Ajax-9B. Measurements: Apache 2.0, attribution Pratik Gandhi.
