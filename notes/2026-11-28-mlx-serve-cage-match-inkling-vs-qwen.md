# mlx-serve cage match: Inkling 2 Mini vs Qwen3.8-27B, 8 coding agents each

Date: 28 November 2026

Two open models each built the same 8 small apps on one [mlx-serve](https://github.com/ddalcu/mlx-serve) 26.11.4 instance, 2 hours per model, 8 [pi](https://github.com/badlogic/pi-mono) coding agents at a time, on my 64GB M5 Pro Mac mini. mlx-serve is David Dalcu's ([@ddalcu](https://x.com/ddalcu)) native Zig server and it bundles mlx 0.32.5. Then I scored which apps actually work. This follows the [27 November 8-agent run](2026-11-27-mlx-serve-8-agents.md).

Hardware: Apple M5 Pro, 64GB unified memory, Mac mini, AC power. A background app was left running at Pratik's request and was not paused or stopped.

## Headline

Across the three runs mlx-serve served 2,214 requests with 0 failed, with 8 agents sharing one instance, and concurrency never had to be lowered. Inkling 2 Mini 4-bit built 8/8 working apps with 67/67 deep tests at 87.2 tok/s aggregate. Qwen3.8-27B 4-bit also built 8/8 working apps (66/67 tests) at 18.5 tok/s. Qwen3.8-27B 8-bit built 6/8 (54/67 tests) at 21.6 tok/s with a 42.7 GiB peak.

![scoreboard](img/2026-11-28-mlx-serve-cage-match-scoreboard.png)

## The runs

| run | weights | tokens | avg tok/s | peak 2 min | requests ok / failed | peak memory | apps working | deep tests |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Inkling 2 Mini 4-bit | local oQ4e-mtp MLX pack | 629,803 | 87.2 | 205.2 | 1,428 / 0 | 37.2 GiB | 8/8 | 67/67 |
| Qwen3.8-27B 4-bit | [EigenLabs/Qwen3.8-27B-4bit-mtp](https://huggingface.co/EigenLabs/Qwen3.8-27B-4bit-mtp) | 133,761 | 18.5 | 79.1 | 359 / 0 | 29.3 GiB | 8/8 | 66/67 |
| Qwen3.8-27B 8-bit | [bluehawana/Qwen3.8-27B-8bit-MTP-MLX](https://huggingface.co/bluehawana/Qwen3.8-27B-8bit-MTP-MLX) | 155,672 | 21.6 | 56.2 | 427 / 0 | 42.7 GiB | 6/8 | 54/67 |

Tokens are the server's own `generation_tokens_total`, and match the sum of pi's per-message output usage to within 0.02%. The Inkling 4-bit run also produced 48 files and 6,283 lines, Qwen 4-bit 48 files and 5,988 lines, Qwen 8-bit 48 files and 5,977 lines.

Charts: [aggregate tok/s](img/2026-11-28-mlx-serve-cage-match-avg-tok-s.png), [apps working](img/2026-11-28-mlx-serve-cage-match-apps-working.png), [output speed over time](img/2026-11-28-mlx-serve-cage-match-tok-s-over-time.png), [peak memory](img/2026-11-28-mlx-serve-cage-match-peak-memory.png).

## What worked and what did not

Same 8 specs for every run (snake, expense tracker, kanban, pomodoro, markdown to HTML, todo API, unit converter, typing test), each in its own sandboxed folder, fresh workspace and fresh server for each model. Scoring was the same for all: a basic run check, then 67 Playwright and unit-level deep tests, plus file and line counts and screenshots.

- Inkling 4-bit: every app passed every deep test.
- Qwen 4-bit: seven of eight perfect; Kanban drag to Done does not work (6/7).
- Qwen 8-bit: Pomodoro throws a JavaScript error on load (2/7). Kanban uses column ids `col-todo` rather than the spec's `todo`, so it fails the spec tests (1/7); an id-tolerant check passes it 7/7. Snake restart leaves the Game over text on screen (6/7). Markdown did not write its sample files (10/11).

These are bugs in what the models wrote. Every request in every run was served.

## Memory

Concurrency stayed at 8 in every run, my memory guard never fired, and swap did not grow. Qwen 8-bit was the tightest: 42.7 GiB server footprint beside the background app, memory pressure at "warn" in 2.5% of samples, and system free memory down to 14%. Qwen 4-bit ran next to the largest background footprint (20.8 GB at its peak).

## Caveats

- Inkling 2 Mini is a mixture-of-experts model and Qwen3.8-27B is dense, so the speed gap mostly reflects architecture. The 4-bit packs come from different authors, so quantization is not apples to apples.
- Deep tests were written before the runs. After the first results I fixed three harness problems (unit converter result parsing, Snake visibility checks, and an added id-tolerant Kanban mode, reported alongside the spec result), then rescored every run, including the earlier Inkling run.
- 30 minute session cap per pi session, then a continue/improve session. Single 2-hour runs, no repeats.
- The official Inkling 2 Mini weights (mixed NVFP4/MXFP8, not true 8-bit) were benchmarked on 27 November and are not part of this scoreboard. There is no true 8-bit Inkling run.
- AI-built demos; a passing check is not full QA.

## Credit

Credit to David Dalcu for mlx-serve, to Thinking Machines for Inkling 2 Mini, and to the Qwen3.8-27B MLX pack authors. Measurements: CC BY 4.0, attribution Pratik Gandhi.

## Data

- Hugging Face dataset: [pratikgx/mlx-serve-cage-match-inkling-vs-qwen3.8-m5-pro-mac-mini](https://huggingface.co/datasets/pratikgx/mlx-serve-cage-match-inkling-vs-qwen3.8-m5-pro-mac-mini)
- Apps and scoreboard: [pratikgx/mlx-serve-8-agents, cage-match/](https://github.com/pratikgx/mlx-serve-8-agents/tree/main/cage-match)
