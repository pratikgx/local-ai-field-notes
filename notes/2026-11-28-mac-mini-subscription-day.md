# One Mac mini, six AI jobs: a subscription day on my M5 Pro

Date: 28 November 2026

I wanted to know how much of what I pay AI subscriptions for my own Mac mini can do. So on one afternoon (13:48 to 16:35, UTC-7) I ran six everyday jobs back to back and measured them: transcribe a long recording, write, build apps with a coding agent, read documents and photos, speak text aloud, and make images. Everything ran locally on my 64GB M5 Pro Mac mini on AC power. A background app was left running at Pratik's request for the whole day and was not paused or stopped, so every number includes it.

Data: [pratikgx/mac-mini-subscription-day-m5-pro-bench](https://huggingface.co/datasets/pratikgx/mac-mini-subscription-day-m5-pro-bench). The chat job also has its own TensorFold-only slice: [pratikgx/qwen3.8-27b-tensorfold-1.3.5-subscription-day-chat-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/qwen3.8-27b-tensorfold-1.3.5-subscription-day-chat-m5-pro-mac-mini-bench).

## Headline

One pass each of transcription, chat, document reading, speech and image generation used 7.68 Wh of whole-machine electricity, measured from the Mac's own power telemetry. The five list-price plans I picked to cover those jobs add up to $78.99 a month (prices below). That is a workload against a price list, not a like-for-like feature comparison: the plans come with different limits and I did not use them.

![energy per job](img/2026-11-28-mac-mini-subscription-day-energy.png)

## The six jobs

Medians of 3 timed runs after a warmup, unless noted.

| Job | Tool + version | Model | Result | Energy | Peak memory |
|---|---|---|---|---|---|
| Transcribe 39.7 min of audio | [mlx-audio](https://github.com/Blaizzy/mlx-audio) 0.6.3 | whisper-large-v3-turbo | 41.6 s, 57.2x real time | 0.55 Wh | 3.7 GB |
| Write 8 prompts (3,459 tokens) | TensorFold 1.3.5 | Qwen3.8-27B 4-bit | 46.2 tok/s | 1.31 Wh | not recorded |
| same | TensorFold 1.3.5 | Qwen3.8-27B 8-bit | 29.2 tok/s | 2.13 Wh | not recorded |
| Coding agent, 3 apps (one run each) | [mlx-serve](https://github.com/ddalcu/mlx-serve) 26.11.4 + [pi](https://github.com/badlogic/pi-mono) 0.73.1 | Qwen3.8-27B 4-bit | 19 min, 2/3 apps, 23/27 tests | not measured | 25.1 GiB |
| same | same | Qwen3.8-27B 8-bit | 17 min, 3/3 apps, 27/27 tests | not measured | 39.9 GiB |
| same | same | Inkling 2 Mini 4-bit | 22 min, 3/3 apps, 27/27 tests | not measured | not recorded |
| Read 6 pages + 6 photo questions | [mlx-vlm](https://github.com/Blaizzy/mlx-vlm) 0.7.11 | Qwen3.8-27B 4-bit | 37.8 s per page, photos 6/6 | 4.41 Wh | 19.1 GB |
| same | mlx-vlm 0.7.11 | Qwen3.8-27B 8-bit | 57.2 s per page, photos 6/6 | 5.97 Wh | 32.6 GB |
| Speak 6.7 min from 1,400 words | mlx-audio 0.6.3 | Kokoro-82M 4-bit and 8-bit | 17.0 s, 23.5x real time (both) | 0.31 Wh | 3.2 GB |
| 10 images, 1024x1024, 4 steps | [mflux](https://github.com/filipstrand/mflux) 0.24.0 | FLUX.2 klein 4B 4-bit | 7.67 s per image | 1.10 Wh | 5.5 GB |
| same | mflux 0.24.0 | FLUX.2 klein 4B 8-bit | 8.11 s per image | 1.43 Wh | 9.0 GB |

![chat](img/2026-11-28-mac-mini-subscription-day-chat.png)
![coding](img/2026-11-28-mac-mini-subscription-day-coding.png)

Other charts: [transcription](img/2026-11-28-mac-mini-subscription-day-transcription.png), [vision](img/2026-11-28-mac-mini-subscription-day-vision.png), [speech](img/2026-11-28-mac-mini-subscription-day-tts.png), [images](img/2026-11-28-mac-mini-subscription-day-image.png), [background app memory](img/2026-11-28-mac-mini-subscription-day-background-app-memory.png).

## What I noticed

- Transcription was fast and cheap: 40 minutes of audio in under a minute for about half a watt-hour (speech was cheaper still at 0.31 Wh).
- 8-bit Qwen was slower than 4-bit in every job (29.2 vs 46.2 tok/s for writing, 57 vs 38 s per page for reading) and used more memory, with no difference in the photo questions. It did finish all three coding apps where 4-bit ran out of time on the first.
- Kokoro speech was identical at 4-bit and 8-bit, which tells me that job is limited by text processing and not by the weights.
- Reading pages was the most energy-hungry job (4.41 Wh) and the longest per pass (266 s), partly because two pages made the model loop until the token cap.

## The background app

A background app was left running at Pratik's request. A read-only monitor sampled it every 5 seconds: memory footprint median 18.7 GB (29% of 64 GB), peak 39.4 GB (62%). The 8-bit chat run used a smaller TensorFold config (1 stream, 16K context) so everything fit beside it.

## Caveats

- **Coding cap:** 12 minutes per app, one run per model, no energy number. Qwen 4-bit's snake game hit the cap (3/7 tests), so that row is a time-limit result and not a verdict on the model.
- **Transcription accuracy:** word error against the book text is 12.0%, but Whisper dropped some passages in long-form decoding and the reader differs from the text in places, so it is not a clean accuracy figure. The first run was slower (58.2 s) while downloads ran; the clean rerun is the headline.
- **Vision:** pages 4 and 6 looped to the token cap in every pass. The median page error is about 1%, the mean is 23.2% (4-bit) and 13.8% (8-bit).
- **Chat configs differ** between 4-bit (default, 8 streams, 32K context) and 8-bit (1 stream, 16K context). The client sends one request at a time, but it is not a pure quantization comparison. A first pass before the energy logger was fixed gave 40.5 and 27.3 tok/s; the spread is not explained.
- **Energy** is whole-machine, from a counter that updates once a minute and is interpolated, so short jobs are approximate.
- **Not run:** Ollama and llama.cpp, so nothing here compares against them. TensorFold (chat) and mlx-serve (coding) are separate jobs and are not compared with each other.
- **List prices** as of 28 November 2026, from the vendors' pages: [ChatGPT Plus](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) $20, [GitHub Copilot Pro](https://github.com/features/copilot/plans) $10, [Otter Pro](https://otter.ai/pricing) $16.99 monthly, [Midjourney Basic](https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans) $10, [ElevenLabs Creator](https://elevenlabs.io/pricing) $22.
- One machine, one day, AI-built demo apps; a passing check is not full QA.

## Credit

Credit to Prince Canuma for mlx-audio and mlx-vlm, to David Dalcu for mlx-serve, to Mario Zechner for pi, to Filip Strand for mflux, to the TensorFold team, and to the model makers: OpenAI (whisper), Alibaba Qwen (Qwen3.8), Thinking Machines (Inkling 2 Mini), hexgrad (Kokoro) and Black Forest Labs (FLUX.2 klein). Measurements: CC BY 4.0, attribution Pratik Gandhi.

## Data

- Hugging Face dataset: [pratikgx/mac-mini-subscription-day-m5-pro-bench](https://huggingface.co/datasets/pratikgx/mac-mini-subscription-day-m5-pro-bench)
- TensorFold-only slice: [pratikgx/qwen3.8-27b-tensorfold-1.3.5-subscription-day-chat-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/qwen3.8-27b-tensorfold-1.3.5-subscription-day-chat-m5-pro-mac-mini-bench)
- Per-job results in this repo: [results/2026-11-28-mac-mini-subscription-day.csv](../results/2026-11-28-mac-mini-subscription-day.csv)
