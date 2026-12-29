# 2026-12-28: Inkling 2 Mini parallel coding agents on my 128GB M5 Max MacBook Pro

Independent local benchmark by Pratik Gandhi ([@pratikg](https://x.com/pratikg)).

**Headline:** On December 28, 2026, I ran 8 parallel pi coding agents by @pidotdev with Inkling 2 Mini by Thinking Machines, served locally by mlx-serve by @ddalcu, on my 128GB M5 Max MacBook Pro. The agents built 16 web apps in 32.2 minutes, entirely on battery. With thinking ON, both the 8-bit and 4-bit builds passed 140 of 149 browser tests, and 14 of 16 apps passed every test. Across four phases, the agents attempted 56 coding tasks covering 313 unique automated tests, for $0.00 in API spend.

- Dataset: [pratikgx/inkling-2-mini-m5-max-coding-agents-bench](https://huggingface.co/datasets/pratikgx/inkling-2-mini-m5-max-coding-agents-bench)
- Model: [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) by Thinking Machines
- Builds: [LM Studio 8-bit MLX](https://huggingface.co/lmstudio-community/Inkling-2-Mini-MLX-8bit), [LM Studio 4-bit MLX](https://huggingface.co/lmstudio-community/Inkling-2-Mini-MLX-4bit)
- Tools: [mlx-serve](https://github.com/ddalcu/mlx-serve) by @ddalcu, [pi](https://github.com/badlogic/pi-mono) by @pidotdev

## Precision

Both LM Studio MLX builds are mixed precision. The "4-bit" build averages about **5.23 bits/weight**, and the "8-bit" build averages about **5.47 bits/weight**. They share the same expert weights (NVFP4/MXFP8) and differ only in 178 small tensors. So the similar scores of the two builds are not a comparison between uniform 4-bit and uniform 8-bit models.

I remapped the tensor layout of both builds so mlx-serve could read them. The remapping scripts are in the dataset. No model weights are included.

## Results

Each phase is a single run of that configuration.

| Phase | Setup | Tests passed | Fully passed tasks | Wall time | Completed generated tokens | Reasoning tokens | Peak memory | Power |
|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | Tier 1, 8-bit MLX, thinking ON | 140/149 | 14/16 | 32.2 min | 266,268 | 97,841 | 54.91 GB | Battery, 96% to 39% |
| 2 | Tier 1, 4-bit MLX, thinking ON | 140/149 | 14/16 | 54.3 min | 260,969 | 102,422 | 56.84 GB | Battery 38%, plugged in mid-run, ended on AC at 69% |
| 3 | Tier 1, 8-bit MLX, thinking off | 135/149 | 12/16 | 48.1 min | 117,348 | 20,382 | 48.78 GB | AC, 74% to 98% |
| 4 | Tier 2, 8-bit MLX, thinking ON | 58/164 | 1/8 | 22.8 min | 27,863 | 17,820 (finished turns only) | 39.98 GB | AC 99%, unplugged near the end, ended on battery at 100% |

Totals across all four phases: **56 coding tasks attempted** (48 Tier 1 app builds and 8 Tier 2 tasks), **313 unique automated tests**, **672,448 completed generated tokens**, **157.4 minutes** of agent run time, **56.84 GB** peak memory, and **$0.00 API spend**. Counting retry sessions, there were 71 agent sessions.

With thinking off (Phase 3), reasoning tokens dropped 79%, from 97,841 to 20,382, compared with the same 8-bit build with thinking ON (Phase 1).

## Tier 1: 16 web apps, 149 Playwright tests

Each agent started from a written spec and built a web app with index.html, app.js and style.css. I graded each app with Playwright browser tests that the agents could not see. If an app did not pass every test, the agent got one retry.

| App | Phase 1: 8-bit, thinking ON | Phase 2: 4-bit, thinking ON | Phase 3: 8-bit, thinking off |
|---|---:|---:|---:|
| 01-pomodoro | 5/9 | 5/9 | 5/9 |
| 02-markdown | 10/10 | 10/10 | 10/10 |
| 03-expenses | 9/9 | 9/9 | 9/9 |
| 04-kanban | 10/10 | 10/10 | 10/10 |
| 05-regex | 9/9 | 9/9 | 9/9 |
| 06-converter | 9/9 | 9/9 | 9/9 |
| 07-habits | 8/8 | 8/8 | 8/8 |
| 08-json | 9/9 | 9/9 | 9/9 |
| 09-flashcards | 5/10 | 5/10 | 5/10 |
| 10-budget | 10/10 | 10/10 | 10/10 |
| 11-palette | 9/9 | 9/9 | 9/9 |
| 12-typing | 9/9 | 9/9 | 9/9 |
| 13-loan | 9/9 | 9/9 | 9/9 |
| 14-csv | 10/10 | 10/10 | 10/10 |
| 15-password | 10/10 | 10/10 | 9/10 |
| 16-timezone | 9/9 | 9/9 | 5/9 |

## Tier 2: 4 backend builds and 4 bug fixes, 164 pytest tests

The harder phase used the 8-bit build with thinking ON. Four agents built multi-file Python backends from scratch, and four fixed bugs in existing codebases. Each task had 15 minutes and, if needed, one 7.5-minute retry.

| Task | Type | Starter baseline | Final |
|---|---|---:|---:|
| t2-01-url-shortener | Backend from scratch | 0/20 | 0/20 |
| t2-02-task-api | Backend from scratch | 0/20 | 0/20 |
| t2-03-ledger-engine | Backend from scratch | 0/20 | 0/20 |
| t2-04-kv-store | Backend from scratch | 0/20 | 0/20 |
| t2-05-fix-scheduler | Bug fix | 10/20 | 10/20 |
| t2-06-fix-markdown-compiler | Bug fix | 15/22 | 15/22 |
| t2-07-fix-query-engine | Bug fix | 13/22 | 13/22 |
| t2-08-fix-rate-limiter | Bug fix | 10/20 | 20/20 |
| **Total** | | **48/164** | **58/164** |

The agents passed 58/164 tests, up from the 48/164 starter baseline, and fully solved 1 of 8 tasks. The rate limiter agent went from 10/20 to 20/20 in 7.8 minutes. The other 7 agents each spent the 15-minute session and the 7.5-minute retry in one long thinking turn, and none of them wrote or edited a file before the time caps ended those sessions (14 cancelled requests).

The server recorded 27,863 completed generated tokens in this phase. About 162,000 more tokens were generated inside the turns that the time caps cut off, estimated from the live token counter. Those are not included in the 672,448 total.

## Charts

![Tier 1 three-way comparison](img/2026-12-28-inkling-2-mini-m5-max-coding-agents_chart1_tier1_three_way.png)

![Tier 2 backend builds and bug fixes](img/2026-12-28-inkling-2-mini-m5-max-coding-agents_chart2_tier2_fullstack_bugfix.png)

![Full study summary](img/2026-12-28-inkling-2-mini-m5-max-coding-agents_chart3_full_study_receipt.png)

## Setup

- Hardware: 128GB Apple M5 Max MacBook Pro, December 28, 2026.
- Runtime: mlx-serve 26.12.6 with MLX 0.33.0, listening only on localhost, up to 8 concurrent requests.
- Agents: 8 parallel pi 1.12.0 coding agents by @pidotdev, in a macOS sandbox that blocked outbound network access except localhost. Node.js 26.15.1.
- Generation: temperature 0, max tokens 32,768 per request.
- Tier 1 time limits: Phases 1 and 2 allowed 30 minutes per session. Phase 3 ran with a 20-minute limit per session.
- Memory: peak physical footprint of the mlx-serve process, reported by the macOS footprint tool, in decimal GB.
- Tokens: completed generated tokens are server counters. Reasoning tokens come from the usage recorded by pi for completed turns. Per-task token counts in the CSV are the ones pi recorded, so their sums can differ slightly from the server totals.

Example server command, with the published folder name:

    mlx-serve --model ~/launch-benchmarks/inkling-coding-study-2026-12-28/models/Inkling-2-Mini-MLX-8bit-mlxserve-layout --host 127.0.0.1 --port 11234 --max-concurrent 8 --metrics --max-tokens 32768 --temp 0

### Confirming the thinking setting

The server logs show the setting that each request actually used:

- Phase 1 and Phase 2: every coding request used thinking=true. The only thinking=false request in each log was a short server smoke test before the agents started.
- Phase 3: every request used thinking=false, with pi sending reasoning_effort "none".
- Phase 4: every request used thinking=true.

In Phases 1, 2 and 4, the pi command includes "--thinking off", but pi was not sending a reasoning setting to the server, so mlx-serve used the model's default, thinking ON. Phase 3 changed the pi configuration to send reasoning_effort "none".

## Caveats

- Only Phase 1 ran entirely on battery, from 96% to 39%. Phase 2 started on battery and was plugged in during the run. Phase 3 ran on AC power. Phase 4 started on AC and was unplugged near the end.
- The wall times of Phases 2 and 3 were inflated by agents getting stuck in their own self-tests. In Phase 2, 12-typing and 16-timezone hit the 30-minute cap. In Phase 3, 15-password hit the 20-minute caps. Do not compare speed across phases using these wall times.
- Thinking off still left some brief reasoning, mostly around tool calls.
- I ran each configuration once. These results are not medians of 3 runs.
- Both builds are mixed precision and share the same expert weights, as described above.
- These are my own test tasks. The scores show what the tests checked, not every aspect of the generated code.
- Tier 2 used only the 8-bit build with thinking ON.

## Files

- [Results by phase CSV](../results/2026-12-28-inkling-2-mini-m5-max-coding-agents.csv)
- [Results by task CSV](../results/2026-12-28-inkling-2-mini-m5-max-coding-agents-tasks.csv)
- [Full dataset on Hugging Face](https://huggingface.co/datasets/pratikgx/inkling-2-mini-m5-max-coding-agents-bench): result JSONs, task prompts, test suites, generated apps and code, run scripts and cleaned server logs.

## License

Measurements, charts, test tasks and notes: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), attribution Pratik Gandhi ([@pratikg](https://x.com/pratikg)). Inkling 2 Mini is by Thinking Machines; the LM Studio MLX builds are listed under the Apache 2.0 license.
