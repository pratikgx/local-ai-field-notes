# Inkling 2 Mini, base vs pi-adapted LoRA, on a 64GB M5 Pro Mac mini

Date: 30 November 2026 (America/Vancouver)

I ran [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) in the [ddalcu/Inkling-2-Mini-MLX-8bit](https://huggingface.co/ddalcu/Inkling-2-Mini-MLX-8bit) pack, with and without the new [harness-hub/Inkling-2-Mini-pi-adapted](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted) rank-32 LoRA, on my 64GB M5 Pro Mac mini. The adapter was trained for the [pi](https://github.com/badlogic/pi-mono) coding agent at reasoning effort high. I reused the same 8-app pi harness as earlier notes, 3 rounds each arm, served by mlx-serve 26.11.0-pr1384.6fa32a5 (thinking on, LoopCD off, 64k context). A background app was paused at the owner's request for this run, then restored.

This is not Terminal-Bench. The harness-hub card's published figures (pi 1.7.0, vLLM, Terminal-Bench 2.1) are their claims and were not repeated here. This run used pi 0.73.1 and an 8192-token output cap, which cut several apps short on both arms.

## Headline

The adapter raised the median of working apps from 3/8 (3, 3, 4) to 5/8 (3, 5, 7), and the median of behaviour tests from 28/67 to 42/67 (best round 56/67). It also used fewer generated tokens and less wall time per working app (41,958 vs 33,251 tokens; 29.3 vs 23.0 minutes).

Solo, the adapter decodes slower: 37.72 tok/s on the base 8-bit pack vs 29.94 tok/s with the adapter, at a 512 token prompt on mlx-lm (effort high, no draft head). That is expected for a LoRA on the same trunk.

![Working apps](img/2026-11-30-inkling-2-mini-pi-adapted-apps-working.png)

![Behaviour tests](img/2026-11-30-inkling-2-mini-pi-adapted-tests.png)

![Solo decode](img/2026-11-30-inkling-2-mini-pi-adapted-solo-decode.png)

## Setup

Working means a basic check PASS and at least 80% of the 67 deep behaviour tests. Both arms used effort high, 8192 output tokens per turn, and an 1800 s session cap. 4-bit was not run: the on-disk oQ4e pack cannot take this LoRA cleanly.

## Results

| metric | base | adapter |
| --- | ---: | ---: |
| working apps, median of 3 rounds | 3/8 (3, 3, 4) | 5/8 (3, 5, 7) |
| behaviour tests, median of 3 rounds | 28/67 | 42/67 (best 56/67) |
| generated tokens per working app | 41,958 | 33,251 |
| minutes per working app | 29.3 | 23.0 |
| tool calls per working app | 23.8 | 22.3 |
| length-capped apps (of 24) | 14 | 10 |
| peak server memory | 32.28 GiB | 34.18 GiB |
| solo mlx-lm decode at 512 | 37.72 tok/s | 29.94 tok/s |

Markdown never produced a passing app on either arm. The usual failure was a `length` stop after 8192 tokens of thinking, often with no files written.

## Credit

Credit to Thinking Machines for Inkling 2 Mini, to the harness-hub team at Hugging Face for the adapter (announced by [@yb2698](https://huggingface.co/yb2698)), to [@pidotdev](https://x.com/pidotdev) for pi, and to [@ddalcu](https://x.com/ddalcu) for mlx-serve.

Measurements: **CC BY 4.0**, attribution **Pratik Gandhi**. The model, 8-bit pack, and adapter are Apache 2.0.

## Data

- Hugging Face: [pratikgx/inkling-2-mini-pi-adapted-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/inkling-2-mini-pi-adapted-m5-pro-mac-mini-bench)
