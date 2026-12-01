# CellGemma E4B on a 64GB M5 Pro Mac mini

Date: 1 December 2026 (America/Los_Angeles)

I ran [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) (Apache 2.0), Google DeepMind's cell-perturbation model, on my 64GB M5 Pro Mac mini. Official transformers 5.24.1, PyTorch 2.15.0 on MPS, bfloat16, macOS 27.2.1. A background app was running.

The tasks are the model card's examples, using the official [`controls_sample.json`](https://huggingface.co/google/cellgemma-e4b/blob/main/controls_sample.json): Tahoe Panobinostat 0.5 uM and K562 MYC knockdown. Temperature 0.7, `max_new_tokens` 8192, median of 3 after 1 warmup. This is not a chat model, so there is no quality suite, and there was no MLX run. Google DeepMind's published evaluations on the model card are their claims; this packet only times those example tasks.

## Headline

The model loaded in 5.80 s (median of 3; the first load was 9.80 s). Weights are 14.4 GB. On Tahoe, peak RSS was 9.42 GB, prefill 2,212 tok/s, decode 19.0 tok/s, TTFT 1.87 s, and the virtual screen took 434 s, hitting the 8,192 token cap on every run. On K562, peak RSS was 5.86 GB, prefill 2,132 tok/s, decode 20.9 tok/s, TTFT 2.10 s, and the virtual screen finished in 46.7 s. All sanity checks passed.

Prefill tok/s is input tokens over time to first token on the generate path. A 251 s virtual-screen figure in `summary.json` mixes the two tasks and is not a useful headline.

![Decode](img/2026-12-01-google-cellgemma-e4b-decode.png)

![Virtual screen time](img/2026-12-01-google-cellgemma-e4b-virtual-screen.png)

![Peak memory](img/2026-12-01-google-cellgemma-e4b-peak-memory.png)

## Credit

Credit to Google DeepMind for CellGemma E4B.

Measurements: **CC BY 4.0**, attribution **Pratik Gandhi**. The model is Apache 2.0. No weights are redistributed here.

## Data

- Hugging Face: [pratikgx/cellgemma-e4b-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/cellgemma-e4b-m5-pro-mac-mini-bench)
