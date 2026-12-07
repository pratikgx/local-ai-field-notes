# Open-ended cage match: Qwen4-35B-A3B vs Inkling 2 Mini, 8 coding agents each

Date: 5 December 2026 (America/Los_Angeles)

A follow-up to the [2-hour cage match](2026-12-05-qwen4-vs-inkling-2-mini-cage-match.md). Two open models each built the same 8 small apps on one [mlx-serve](https://github.com/ddalcu/mlx-serve) 26.12.2 instance, 8 [pi](https://github.com/badlogic/pi-mono) coding agents at a time, on my 64GB M5 Pro Mac mini. mlx-serve is David Dalcu's ([@ddalcu](https://x.com/ddalcu)) native Zig server and it bundles MLX 0.33.0. This time thinking was off, the reply cap was 32,768 tokens, and each agent kept going until it declared its app done. Then I scored the apps with the same 67 behaviour tests as the 2-hour round and the [28 November cage match](2026-11-28-mlx-serve-cage-match-inkling-vs-qwen.md).

Hardware: Apple M5 Pro, 64GB unified memory, Mac mini, AC power. A background app was paused at Pratik's request.

Qwen4 ran from 7:21 PM to 10:45 PM on 5 December. Inkling 2 Mini ran from 10:46 PM to 10:59 PM on 5 December. Neither model hit the 3 hour 45 minute per-model hard cap. No agent crashed. All 16 agents wrote a `DONE` file.

The public dataset is [pratikgx/qwen4-vs-inkling-2-mini-open-ended-cage-match-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/qwen4-vs-inkling-2-mini-open-ended-cage-match-m5-pro-mac-mini-bench). Raw numbers are also in [results/2026-12-05-qwen4-vs-inkling-2-mini-open-ended-cage-match.json](../results/2026-12-05-qwen4-vs-inkling-2-mini-open-ended-cage-match.json).

## Headline

Inkling 2 Mini 4-bit passed 67/67 deep tests and built 7/8 working apps, and it finished all 8 apps in 12 minutes 0 seconds (719.8 s). Qwen4-35B-A3B 4-bit passed 57/67 tests and built 5/8 working apps, and it needed 3 hours 22 minutes 28 seconds (12,147.9 s). In the first 12 minutes, with all agents still going, Inkling averaged 154.0 tok/s and Qwen4 averaged 146.5 tok/s. Peak 2-minute output was 211.6 tok/s vs 169.5 tok/s. Memory peaked at 38.6 GiB for Inkling and 41.1 GiB for Qwen4. The server served 2,478 Qwen4 requests and 122 Inkling requests, with 0 failed in both runs.

This is not a fair comparison with the 2-hour round on speed or token totals. That round used a fixed 2-hour window, thinking on, and an 8,192-token reply cap. This round is open-ended, thinking off, and a 32,768-token reply cap. The 2-hour scores were Qwen4 47/67 and 6/8, Inkling 41/67 and 5/8.

![scoreboard](img/2026-12-05-qwen4-vs-inkling-2-mini-open-ended-cage-match-scoreboard.png)

![dashboard](img/2026-12-05-qwen4-vs-inkling-2-mini-open-ended-cage-match-dashboard.png)

![time to finish](img/2026-12-05-qwen4-vs-inkling-2-mini-open-ended-cage-match-time.png)

## The runs

| run | weights | whole-set time | tests | apps working | first 12 min tok/s | peak 2 min | requests ok / failed | peak memory |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Qwen4-35B-A3B 4-bit | [mlx-community/Qwen4-35B-A3B-4bit-text](https://huggingface.co/mlx-community/Qwen4-35B-A3B-4bit-text) | 3 h 22 min 28 s | 57/67 | 5/8 | 146.5 | 169.5 | 2,478 / 0 | 41.1 GiB |
| Inkling 2 Mini 4-bit | local oQ4e-mtp MLX pack (same pack as 28 November) | 12 min 0 s | 67/67 | 7/8 | 154.0 | 211.6 | 122 / 0 | 38.6 GiB |

Tokens generated were 557,419 for Qwen4 and 114,028 for Inkling (server `generation_tokens_total`, accumulated across Qwen4's mid-run restart). Those totals are not a fair speed comparison, because the runs lasted for very different times. Qwen4 wrote 96 files and 7,717 lines; Inkling wrote 94 files and 4,881 lines.

"Working" means the basic run check passes and at least 80% of the deep tests pass, the same rule as the 2-hour round.

## What worked and what did not

Same 8 specs for both runs, each in its own sandboxed folder, fresh workspace and fresh server for each model. Every agent declared its app done. That is not the same as passing the tests.

| app | Qwen4 | Qwen4 time | Inkling | Inkling time |
|---|---|---:|---|---:|
| Snake | broken 4/7 | 23.8 min | works 7/7 | 8.9 min |
| Expenses | works 7/7 | 16.6 min | works 7/7 | 9.3 min |
| Kanban | broken 1/7 | 16.3 min | works 7/7 | 7.7 min |
| Pomodoro | works 7/7 | 6.8 min | works 7/7 | 8.2 min |
| Markdown to HTML | hidden check failed 11/11 | 202.5 min | hidden check failed 11/11 | 10.5 min |
| Todo API | works 9/9 | 8.9 min | works 9/9 | 8.4 min |
| Unit converter | works, with a bug 10/11 | 34.7 min | works 11/11 | 12.0 min |
| Typing test | works 8/8 | 13.9 min | works 8/8 | 9.5 min |

Both Markdown apps passed all 11 behaviour tests but missed `<ol>` on a hidden ordered-list input, so they do not count as working. Qwen4's Snake failed movement, wall game-over, and restart. Qwen4's Kanban failed the basic id check and 6 of 7 behaviour tests. Qwen4's unit converter missed the live "10 km = 6.2137 miles" test. Qwen4's Markdown took 6 sessions and 2,093 of its 2,478 requests.

Both models wrote Markdown and the Typing test this time, which neither had built in the 2-hour round.

These are bugs and gaps in what the models wrote. Every request in both runs was served.

## Memory and the Qwen4 concurrency drop

Inkling peaked at 38.6 GiB. Swap did not grow during the Inkling run (it started at 1,717 MB left over from Qwen4). Concurrency stayed at 8.

Qwen4 peaked at 41.1 GiB. Swap started at 270 MB and grew to 6,984 MB. At 9:57:47 PM, 2 hours 36 minutes into the Qwen4 run, the automatic memory guard restarted mlx-serve and dropped `--max-concurrent` from 8 to 6 (pressure level 2, swap 6,886 MB). At that point only the Markdown agent was still running, so the 8-agent portion of the run is unaffected, but the late Markdown tail is not the same server process. The 2-hour round had no memory-guard restart and almost no swap growth.

## Caveats

- This is not apples to apples with the 2-hour round. That round used a fixed 2-hour window, thinking on, an 8,192-token reply cap, and a 65,536-token context window. This round is open-ended until done, thinking off, a 32,768-token reply cap, and a 98,304-token context window. The engine (mlx-serve 26.12.2), the 4-bit models, the 8 specs, the 67 tests, and the Mac mini are the same.
- Token totals and whole-run average tok/s are not a fair speed comparison. Inkling's entire run is 12 minutes with 8 agents still going. Qwen4 spent most of 3 hours 22 minutes with only Markdown still running. Prefer the first-12-minute average and the peak 2-minute window.
- Qwen4's server dropped from 8 to 6 concurrent at 2 hours 36 minutes, after swap grew to about 7.0 GB, while only Markdown was still running.
- Inkling started with leftover swap from the Qwen4 run. Swap did not grow during Inkling.
- Per-app finish times are not independent. Once some agents stop, the others get more of the server.
- Agents declared done themselves. Qwen4 marked Snake and Kanban done even though those apps do not work under the tests.
- Inkling's oQ4e-mtp pack ships a built-in MTP draft head. The mlx-community Qwen4 4-bit text pack does not.
- Single open-ended runs, no repeats. There is no 8-bit arm. The Qwen4 8-bit pack does not fit in 64 GB.
- Qwen4's server prompt-token and prefix-cache counters grew to about 398 million before the restart and are not treated as a reliable comparable figure.
- AI-built demos; a passing check is not full QA.

## Credit

Credit to David Dalcu for mlx-serve, to Thinking Machines for Inkling 2 Mini, and to the Qwen4 MLX pack authors. Measurements: CC BY 4.0, attribution Pratik Gandhi.

## Data

- Hugging Face dataset: [pratikgx/qwen4-vs-inkling-2-mini-open-ended-cage-match-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/qwen4-vs-inkling-2-mini-open-ended-cage-match-m5-pro-mac-mini-bench)
- 2-hour round: [pratikgx/qwen4-vs-inkling-2-mini-cage-match-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/qwen4-vs-inkling-2-mini-cage-match-m5-pro-mac-mini-bench)
- 28 November run: [pratikgx/mlx-serve-cage-match-inkling-vs-qwen3.8-m5-pro-mac-mini](https://huggingface.co/datasets/pratikgx/mlx-serve-cage-match-inkling-vs-qwen3.8-m5-pro-mac-mini)
