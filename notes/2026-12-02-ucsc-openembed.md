# UCSC OpenEmbed on a 64GB M5 Pro Mac mini

Date: 2 December 2026 (America/Los_Angeles)

I ran the [UCSC VLAA OpenEmbed](https://huggingface.co/collections/UCSC-VLAA/openembed) family (0.8B, 2B, 4B, and 9B) on my 64GB M5 Pro Mac mini, macOS 27.2.1, with PyTorch 2.15.0 on the Mac GPU (MPS) in bfloat16, transformers 5.25.1, and sentence-transformers 6.3.0. There is no MLX port. Embeddings follow the official model-card Transformers path (the last hidden state at the `<embedding>` token, L2-normalized). A background app was running throughout and was not paused.

transformers fell back to reference implementations of `causal_conv1d_fn` and `chunk_gated_delta_rule` on MPS, which the library flags as correct but slower. The lab's MMEB-V2, DOCCI, and ViDoRe figures are their claims and were not repeated here.

The public dataset is [pratikgx/openembed-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/openembed-m5-pro-mac-mini-bench). Credit to the UCSC VLAA team for OpenEmbed ([paper](https://huggingface.co/papers/2612.02432), arXiv:2612.02432). The weights are CC BY-NC 4.0, fine-tuned from Qwen3.5, and are not in the dataset.

## Headline

All four sizes run locally in bf16 next to a background app, and all four match the official embedding code to a cosine of at least 0.999. On a 200-photo retrieval check, recall@1 was 93.8% for 0.8B and 2B, 94.8% for 4B, and 96.0% for 9B.

The 0.8B model loaded in 0.83 s, peaked at 3.0 GB of MPS memory, embedded short text at 56.5 items/s (batch 32, median of 3 after 1 warmup), and embedded photos at 12.9 images/s (batch 1, median of 5). The 2B model is the short-text speed leader at 76.9 items/s (batch 8, median of 3) and holds 10.7 images/s (batch 8), at 5.9 GB. The 4B model embedded photos at 5.81 images/s and short text at 21.3 items/s in the first session (a later session reached 32.3 items/s at the same batch). The 9B model is 16.8 GB of weights and still fits, at 24.1 short-text items/s (batch 8, median of 5 after the first pass aborted) and 3.71 images/s, peaking at 19.4 GB.

Load times are a median of 3. The first 9B load took 47.1 s and hit memory pressure level 4. MPS driver peaks were 4.7, 8.4, 15.1, and 22.7 GB.

![Photo embedding speed](img/2026-12-02-ucsc-openembed-photos.png)

![Hard text-to-photo recall](img/2026-12-02-ucsc-openembed-hard-recall.png)

![Peak memory](img/2026-12-02-ucsc-openembed-memory.png)

## Load and memory

| Size | Params | Dim | Weights (bf16) | Load median | Load first | MPS alloc peak | MPS driver peak |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.8B | 0.85B | 1024 | 1.71 GB | 0.83 s | 1.01 s | 3.0 GB | 4.7 GB |
| 2B | 2.21B | 2048 | 4.43 GB | 1.26 s | 1.95 s | 5.9 GB | 8.4 GB |
| 4B | 4.54B | 2560 | 9.08 GB | 4.70 s | 14.3 s | 11.8 GB | 15.1 GB |
| 9B | 8.39B | 4096 | 16.8 GB | 21.3 s | 47.1 s | 19.4 GB | 22.7 GB |

Revisions: OpenEmbed-0.8B `703b111c`, OpenEmbed-2B `8a4e74b6`, OpenEmbed-4B `9c903f62`, OpenEmbed-9B `a079bdc2`.

## Throughput

Headline cells prefer the stable measurement (low spread). Full batch grids are in the dataset (`TABLES.md`).

| Size | Short text, items/s | 512-token passages, items/s | Photos, images/s | Document pages, pages/s |
| --- | --- | --- | --- | --- |
| 0.8B | 56.5 at batch 32 (median of 3, 2.9% spread) | 7.48 at batch 8 (median of 3). A 5-run rerun at batch 16 was 12.2 items/s (1.9% spread). | 12.9 at batch 1 (median of 5, 1.0% spread) | 1.34 at batch 4 (median of 3, 0.3% spread) |
| 2B | 76.9 at batch 8 (median of 3, 2.8% spread) | 6.28 at batch 1 (median of 3, 4.7% spread) | 10.7 at batch 8 (median of 3, 0.4% spread) | 0.71 at batch 1 (median of 3, 1.7% spread) |
| 4B | 21.3 at batch 8 (median of 3, 1.5% spread). A later session reached 32.3 (median of 5, 1.4% spread). | 3.10 at batch 1 (median of 3, 5.4% spread) | 5.81 at batch 4 (median of 3, 0.4% spread) | 0.58 at batch 1 (median of 3, 7.9% spread) |
| 9B | First pass aborted at batch 1. 5-run rerun: 24.1 at batch 8 (0.4% spread) | 2.13 at batch 1 (median of 3, 5.9% spread) | 3.71 at batch 1 (median of 3, 3.1% spread) | 0.28 at batch 4 (median of 3, 3.8% spread) |

2B being faster than 0.8B on short text at batch 8 and 32 is what this run measured. Passage and photo rankings otherwise go the expected way, aside from noisy 0.8B photo batches that were not used as a headline.

## Retrieval

The small 40-photo / 12-page set is near ceiling (97.5% to 100% recall@1) and should not be read as a model ranking. The hard 200-photo gallery is the useful quality signal.

| Size | Hard text to photo, 400 queries, recall@1 / @5 / MRR | Hard text to page, 24 queries, recall@1 / @5 / MRR |
| --- | --- | --- |
| 0.8B | 93.8% / 99.2% / 0.963 | 91.7% / 95.8% / 0.943 |
| 2B | 93.8% / 99.5% / 0.964 | 91.7% / 95.8% / 0.943 |
| 4B | 94.8% / 99.2% / 0.968 | 91.7% / 95.8% / 0.937 |
| 9B | 96.0% / 99.5% / 0.977 | 91.7% / 95.8% / 0.938 |

Mixing the 96 document pages into the same gallery did not change caption or document recall. The hard document set is 22 of 24 queries correct at rank 1 on every size, so it does not separate the models. This is a local sanity check, not MMEB-V2 or ViDoRe.

## Cross-check

Nine fixed inputs, MPS bf16 vs a CPU reference of the same Transformers code. Lowest cosine: 0.99914 (0.8B), 0.99940 (2B), 0.99926 (4B), 0.99941 (9B). Sentence-Transformers on MPS bf16 matched the Transformers path to the same precision. The 4B and 9B CPU references use a bf16 language model and an fp32 vision tower, because a full fp32 4B reference next to the background app hit critical memory pressure.

## Claims check

The paper reports MMEB-V2 image and VisDoc scores of 74.9 / 78.5 (0.8B), 79.1 / 80.5 (2B), 80.5 / 81.6 (4B), and 81.1 / 82.4 (9B). Those benchmarks were not run here. The local 200-photo ranking moves in the same direction, with a much smaller set and a different metric.

## Caveats

- A background app was running for every measurement.
- No MLX build. transformers fell back to reference attention kernels on MPS.
- Some batch settings had run-to-run spread over 10%. Headline numbers prefer the stable cells.
- 4B short-text speed moved across sessions (21.3 vs 32.3 items/s at batch 8). Those sessions are not mixed into one row.
- Retrieval sets are small and fixed. The hard document set does not separate the four sizes.
- OpenEmbed weights are CC BY-NC 4.0 and are not redistributed.
