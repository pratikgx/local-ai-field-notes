# Qwen4-35B-A3B vs Inkling 2 Mini cage match, 8 coding agents each

Date: 4 to 5 December 2026 (America/Los_Angeles)

Two open models each built the same 8 small apps on one [mlx-serve](https://github.com/ddalcu/mlx-serve) 26.12.2 instance, 2 hours per model, 8 [pi](https://github.com/badlogic/pi-mono) coding agents at a time, on my 64GB M5 Pro Mac mini. mlx-serve is David Dalcu's ([@ddalcu](https://x.com/ddalcu)) native Zig server and it bundles MLX 0.33.0. Then I scored which apps actually work with the same 67 behaviour tests as the [28 November cage match](2026-11-28-mlx-serve-cage-match-inkling-vs-qwen.md).

Hardware: Apple M5 Pro, 64GB unified memory, Mac mini, AC power. A background app was paused at Pratik's request.

Qwen4 ran from 10:59 PM on 4 December to 12:59 AM on 5 December. Inkling 2 Mini ran from 1:01 AM to 3:01 AM on 5 December.

The public dataset is [pratikgx/qwen4-vs-inkling-2-mini-cage-match-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/qwen4-vs-inkling-2-mini-cage-match-m5-pro-mac-mini-bench). Raw numbers are also in [results/2026-12-05-qwen4-vs-inkling-2-mini-cage-match.json](../results/2026-12-05-qwen4-vs-inkling-2-mini-cage-match.json).

A follow-up open-ended run, with thinking off, is in [Open-ended cage match: Qwen4-35B-A3B vs Inkling 2 Mini](2026-12-05-qwen4-vs-inkling-2-mini-open-ended-cage-match.md).

## Headline

Qwen4-35B-A3B 4-bit passed 47/67 deep tests and built 6/8 working apps, at 135.0 tok/s aggregate, with a 34.9 GiB peak. Inkling 2 Mini 4-bit passed 41/67 tests and built 5/8 working apps, at 112.6 tok/s, with a 46.7 GiB peak. Together the server served 1,072 requests with 0 failed. Swap never grew, and concurrency stayed at 8.

![scoreboard](img/2026-12-05-qwen4-vs-inkling-2-mini-cage-match-scoreboard.png)

![dashboard](img/2026-12-05-qwen4-vs-inkling-2-mini-cage-match-dashboard.png)

## The runs

| run | weights | tokens | avg tok/s | peak 2 min | requests ok / failed | peak memory | apps working | deep tests |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Qwen4-35B-A3B 4-bit | [mlx-community/Qwen4-35B-A3B-4bit-text](https://huggingface.co/mlx-community/Qwen4-35B-A3B-4bit-text) | 973,595 | 135.0 | 184.4 | 512 / 0 | 34.9 GiB | 6/8 | 47/67 |
| Inkling 2 Mini 4-bit | local oQ4e-mtp MLX pack (same pack as 28 November) | 812,282 | 112.6 | 178.9 | 560 / 0 | 46.7 GiB | 5/8 | 41/67 |

Tokens are the server's own `generation_tokens_total`. Qwen4 also wrote 41 files and 5,882 lines; Inkling wrote 34 files and 6,078 lines.

Charts: [aggregate tok/s](img/2026-12-05-qwen4-vs-inkling-2-mini-cage-match-avg-tok-s.png), [output speed over time](img/2026-12-05-qwen4-vs-inkling-2-mini-cage-match-tok-s-over-time.png).

## What worked and what did not

Same 8 specs for both runs (snake, expense tracker, kanban, pomodoro, markdown to HTML, todo API, unit converter, typing test), each in its own sandboxed folder, fresh workspace and fresh server for each model.

- Both models passed Snake, Expenses, the Todo API and the Unit converter on every deep test.
- Qwen4's Pomodoro passed 7/7. Inkling never wrote Pomodoro's files (0/7).
- Inkling's Kanban passed 7/7. Qwen4's missed the delete-card test (6/7).
- Neither model built Markdown to HTML (0/11) or the Typing test (0/8).

The apps that were not built failed the same way: replies used the full 8,192-token output cap on thinking, and the session ended before a file was written. mlx-serve 26.12.2 turns thinking on by default, and every request in both runs had it on. Qwen4 hit that cap on 79 of 95 sessions; Inkling hit it on 49 of 70.

These are bugs and gaps in what the models wrote. Every request in both runs was served.

## Memory

Concurrency stayed at 8, the memory guard never fired, and swap did not grow. Inkling was the tighter of the two, at 46.7 GiB peak and 21% system free memory at the low point. Qwen4 peaked at 34.9 GiB, with free memory bottoming at 37%. Memory pressure never reached "warn".

## Caveats

- Thinking was on for both models. On 28 November every request had thinking off. That is a large part of why Markdown, the Typing test, and Inkling's Pomodoro were not built, and why tonight's Inkling score (41/67) cannot be compared with the 67/67 from 28 November.
- Inkling's oQ4e-mtp pack ships a built-in MTP draft head. The mlx-community Qwen4 4-bit text pack does not.
- 28 November used mlx-serve 26.11.4 with a background app left running. This run used 26.12.2 with that background app paused.
- 30 minute session cap per pi session, then a continue/improve session. Single 2-hour runs, no repeats.
- There is no 8-bit arm. The Qwen4 8-bit pack does not fit in 64 GB.
- AI-built demos; a passing check is not full QA.

## Credit

Credit to David Dalcu for mlx-serve, to Thinking Machines for Inkling 2 Mini, and to the Qwen4 MLX pack authors. Measurements: CC BY 4.0, attribution Pratik Gandhi.

## Data

- Hugging Face dataset: [pratikgx/qwen4-vs-inkling-2-mini-cage-match-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/qwen4-vs-inkling-2-mini-cage-match-m5-pro-mac-mini-bench)
- 28 November run: [pratikgx/mlx-serve-cage-match-inkling-vs-qwen3.8-m5-pro-mac-mini](https://huggingface.co/datasets/pratikgx/mlx-serve-cage-match-inkling-vs-qwen3.8-m5-pro-mac-mini)
