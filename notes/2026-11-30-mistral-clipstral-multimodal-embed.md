# Clipstral (Mistral Multimodal Embed 1B)

Date: 2026-11-30

Measured on 30 November 2026 on my 64GB M5 Pro Mac mini. Clipstral is Mistral's 1.24B open-weight dual encoder for images, video and multilingual text, released the same morning under Apache 2.0 as [mistralai/mistral-multimodal-embed-1B](https://huggingface.co/mistralai/mistral-multimodal-embed-1B). All credit for the model goes to [Mistral AI](https://mistral.ai/news/mistral-multimodal-embed). I ran Mistral's own PyTorch inference code on the Mac GPU (MPS).

This is an embedding model, not a chat model, so the headline is images, clips and texts per second, not tokens per second. The headline dtype is **bfloat16**, the one Mistral quotes for NVIDIA GPU. I also ran float32 and float16 on MPS, plus a CPU float32 retrieval check.

At the default 448 px keep_ratio setting it embedded 22.5 images/s. 16-frame video clips ran at 6.58 clips/s at 224 px. Short English captions went through at 120.6 texts/s one at a time and 1,047.5 texts/s when batched. Peak MPS memory was 7.57 GiB. Weights loaded in 1.52 seconds in a fresh process.

A background app was running throughout. It was not paused.

The public dataset is [pratikgx/clipstral-mistral-multimodal-embed-1b-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/clipstral-mistral-multimodal-embed-1b-m5-pro-mac-mini-bench).

## The setup

- Mac mini, Apple M5 Pro, 64 GB unified memory, macOS 27.2.1 (Build 26B131).
- A background app was running throughout. It was not paused.
- Official weights, 1,241,620,225 parameters counted from the loaded model, 2.48 GB on disk at bfloat16. Python 3.13.16, torch 2.15.0, torchvision 0.29.2, transformers 5.24.1. Official inference is `AutoModel.from_pretrained(..., trust_remote_code=True)`. MPS is not in Mistral's published test matrix (CPU float32 and NVIDIA GPU bfloat16). It worked here for all three MPS dtypes.
- Default image transform is `keep_ratio` at 448 px (longer side, aspect preserved). Video uses 16 evenly spaced frames.
- 1 warmup, then 3 timed runs, reported as the median, with `torch.mps.synchronize()`. Encode-only image and video numbers exclude decode and preprocessing except where labelled end-to-end.
- No official or community MLX build was available, so there is no MLX number.

```bash
cd ~/launch-benchmarks/clipstral-2026-11-30
source .venv/bin/activate
python scripts/bench.py --device mps --dtype bfloat16 \
  --model models/mistral-multimodal-embed-1B \
  --testset testset \
  --out results/mps_bfloat16.json
python scripts/load_time.py "$(which python)" \
  models/mistral-multimodal-embed-1B mps bfloat16 results/load_mps_bf16.json
```

## Results (MPS, bfloat16)

Images per second, keep_ratio, native aspect, encode only:

| Longer side | Batch 1 | Batch 16 |
| --- | ---: | ---: |
| 224 px | 66.4 | 84.2 |
| 448 px (default) | 22.5 | 23.2 |
| 512 px | 16.4 | 16.7 |
| 1024 px | 3.61 | 3.54 |

16-frame video clips, decode excluded: 6.58 clips/s at 224 px (batch 1) and 1.62 clips/s at 448 px. Short English texts: 120.6 /s at batch 1 and 1,047.5 /s batched (that batched cell had a 14.9% spread). Fresh-process load: 1.52 s. Peak MPS driver memory: 7.57 GiB.

![Image embedding throughput](img/2026-11-30-mistral-clipstral-images-per-s.png)

![Video embedding throughput](img/2026-11-30-mistral-clipstral-video-clips-per-s.png)

On the same script and inputs, float32 was about three times slower (6.22 images/s at 448 px, 2.42 clips/s at 224 px) and peaked at 13.15 GiB MPS. float16 was close to bfloat16 (20.9 images/s at 448 px, 6.55 clips/s at 224 px) at the same 7.57 GiB peak.

![Throughput by dtype](img/2026-11-30-mistral-clipstral-dtype-compare.png)

## Retrieval sanity check

A fixed probe of 20 Wikimedia Commons stills and 10 short Commons clips, with English, multilingual and long captions. Top-1 and top-5 were 100% on text-to-image, image-to-text, text-to-video and video-to-text, including French, German, Spanish and Japanese captions, on all three MPS dtypes and on CPU float32.

That set is a distinctive class-level sanity check, not a public retrieval benchmark. It does not reproduce Mistral's 37-benchmark protocol (they report 80.2 image-retrieval R@1 and 64.0 video-retrieval R@1 among open encoders up to 4B), so I do not compare the two.

Example match: "the Taj Mahal in Agra" retrieved taj_mahal at cosine 0.242, then eiffel_tower at 0.121.

## Caveats

- A background app was running throughout. It was not paused. Do not treat these as idle-machine numbers.
- Official docs do not list MPS. It worked here on torch 2.15.0.
- The 1,047.5 batched short-EN figure had a 14.9% spread. A few float32 cells at 1024 px and 448 px video also exceeded 10% spread.
- bfloat16 memory figures are from the third process in the session, so they are warm. The colder float32 process peaked at 7.30 GiB RSS at load.
- The retrieval set is small and easy by design.
- No MLX path was available.

## Files

- Dataset: [pratikgx/clipstral-mistral-multimodal-embed-1b-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/clipstral-mistral-multimodal-embed-1b-m5-pro-mac-mini-bench), with raw runs, scripts, charts and the fixed test set
- Charts: [images/s](img/2026-11-30-mistral-clipstral-images-per-s.png), [clips/s](img/2026-11-30-mistral-clipstral-video-clips-per-s.png), [dtype comparison](img/2026-11-30-mistral-clipstral-dtype-compare.png)
- Copy of the results table: [results/2026-11-30-mistral-clipstral-multimodal-embed.csv](../results/2026-11-30-mistral-clipstral-multimodal-embed.csv)
