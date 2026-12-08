# Cohere Transcribe 2 (2B) and Transcribe 2 Nano (450M) on a 64GB M5 Pro Mac mini

Date: 7 December 2026 (America/Los_Angeles)

I ran Cohere's open-weight speech recognition models, [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) (2B) and [Cohere Transcribe 2 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) (450M), on my 64GB M5 Pro Mac mini. Both are Apache 2.0 and transcribe 14 languages. I used [mlx-audio](https://github.com/Blaizzy/mlx-audio) by [@Prince_Canuma](https://x.com/Prince_Canuma), mlx-audio 0.6.10 installed from GitHub main at commit `602f00a469c025b8f48d6d95565f593aa49e12b6`, because the Cohere Transcribe 2 support (PR #1281) was not in the PyPI 0.6.10 release. For comparison I ran Whisper large-v3-turbo with mlx-whisper on the same clips and with the same scoring.

Hardware: Apple M5 Pro, 64GB unified memory, Mac mini, macOS 27.2.1, AC power. A background app was running. Medians were used.

The public dataset is [pratikgx/cohere-transcribe-2-m5-pro-mac-mini-bench](https://huggingface.co/datasets/pratikgx/cohere-transcribe-2-m5-pro-mac-mini-bench). The summary numbers are also in [results/2026-12-07-cohere-transcribe-2.json](../results/2026-12-07-cohere-transcribe-2.json) and [results/2026-12-07-cohere-transcribe-2.csv](../results/2026-12-07-cohere-transcribe-2.csv).

## Headline

Nano transcribed 1 hour of audio in 14.3 to 19.4 seconds (185x to 252x real time, depending on build). The 2B took 31.8 to 41.3 seconds (87x to 113x). Whisper large-v3-turbo took 49.1 seconds (73x).

On accuracy the 2B had the lowest word error rate: 1.16% on LibriSpeech test-clean and 2.41% on test-other. Nano scored 1.34% and 3.06%. Whisper turbo scored 1.63% and 3.57%. A paired bootstrap says the 2B is better than Whisper turbo on both sets, and Nano is better than or tied with Whisper turbo.

## Results

| Build | Size GB | Load s | 1 h audio wall s (median) | x real time | Peak MLX GB | WER test-clean % | WER test-other % | 1 h long-form WER % |
|---|---|---|---|---|---|---|---|---|
| Transcribe 2 (2B) bf16 | 4.34 | 0.63 | 41.3 (n=3, range 40.9-41.7) | 87x | 4.80 | 1.16 | 2.41 | 1.53 |
| Transcribe 2 (2B) 8-bit | 2.57 | 0.49 | 35.9 (n=6, range 32.9-42.6) | 100x | 3.04 | 1.21 | 2.41 | 1.54 |
| Transcribe 2 (2B) 6-bit | 2.10 | 0.50 | 32.3 (n=3, range 31.8-32.7) | 112x | 2.57 | 1.16 | 2.38 | 1.55 |
| Transcribe 2 (2B) 4-bit* | 1.62 | 0.48 | 31.8 (n=6, range 29.8-36.1) | 113x | 2.10 | 1.16 | 2.38 | 1.55 |
| Transcribe 2 Nano bf16 | 0.94 | 0.33 | 19.4 (n=6, range 19.3-23.4) | 185x | 1.37 | 1.34 | 3.06 | 1.82 |
| Transcribe 2 Nano 8-bit | 0.56 | 0.31 | 15.8 (n=3, range 15.8-15.8) | 228x | 0.99 | 1.39 | 3.06 | 1.79 |
| Transcribe 2 Nano 6-bit | 0.47 | 0.30 | 15.3 (n=3, range 15.2-16.1) | 236x | 0.89 | 1.34 | 3.03 | 1.79 |
| Transcribe 2 Nano 4-bit* | 0.36 | 0.31 | 14.3 (n=6, range 14.1-19.5) | 252x | 0.79 | 1.55 | 3.03 | 1.77 |
| Whisper large-v3-turbo fp16 | 1.61 | 0.87 | 49.1 (n=3, range 48.5-49.6) | 73x | 4.28 | 1.63 | 3.57 | 8.44 |

\* Community 4-bit build from nativ-community. There is no mlx-community or Cohere 4-bit build. The bf16, 8-bit and 6-bit builds are from mlx-community.

Speed is the median of 3 runs. Four builds had runs that differed by more than 10% (2B 8-bit, 2B 4-bit, Nano bf16, Nano 4-bit), so I ran 3 more and report the median of 6.

![time to transcribe 1 hour](img/2026-12-07-cohere-transcribe-2-hour_of_audio_wall_time.png)

![times faster than real time](img/2026-12-07-cohere-transcribe-2-x_realtime.png)

![WER test-clean](img/2026-12-07-cohere-transcribe-2-wer_test_clean.png)

![WER test-other](img/2026-12-07-cohere-transcribe-2-wer_test_other.png)

![peak memory](img/2026-12-07-cohere-transcribe-2-peak_memory.png)

![model size](img/2026-12-07-cohere-transcribe-2-model_size.png)

![speed vs accuracy](img/2026-12-07-cohere-transcribe-2-speed_vs_accuracy.png)

## Method

- Speed: one 3,613 second (60.2 minute) file made by joining 540 LibriSpeech test-clean utterances in speaker and chapter order with 0.25 second gaps. Each run is a fresh process: load, one discarded 30 second warmup, then one timed full-hour transcription. Greedy decoding, `language="en"`, `transcript_mode="clean"`, no word timestamps. Load time is warm, with the files already in the OS page cache. Peak memory is MLX's reported peak during the timed hour.
- Quality: 200 seeded-random (`random.Random(0)`) utterances each from LibriSpeech test-clean and test-other, each file transcribed separately. Whisper's `EnglishTextNormalizer` on reference and hypothesis, corpus WER with jiwer. Same clips and normalizer for all builds, including Whisper.
- Whisper large-v3-turbo via mlx-whisper: `language="en"`, `temperature=0.0` (no fallback), word timestamps off, defaults otherwise (`condition_on_previous_text=True`).
- Versions: mlx 0.32.5, mlx-audio 0.6.10 (GitHub commit `602f00a469c025b8f48d6d95565f593aa49e12b6`), mlx-whisper 0.4.3, jiwer 4.0.0, whisper-normalizer 1.0.1, Python 3.12.15. The exact commands and scripts are in the dataset.

## Whisper long-form caveat

With the fixed settings above (temperature 0, no fallback, `condition_on_previous_text=True`), Whisper fell into a repetition loop on the 1 hour file and scored 8.44% long-form WER (468 inserted words). A one-off rerun with `condition_on_previous_text=False` took 45.7 seconds and scored 2.09% long-form WER. The Cohere 2B bf16 scored 1.53% and Nano bf16 scored 1.82% on the same file. Treat 8.44% as a failure of those exact settings, not Whisper's typical accuracy. The speed column uses the original fixed settings.

## Quick checks

Word timestamps: they exist and work in mlx-audio. Speed with timestamps on, 1 run each: 2B bf16 82x real time (versus 87x off), Nano bf16 130x (versus 185x). On 10 test-clean clips both Cohere models gave timestamps that always move forward. I checked the first 5 against an energy threshold, not a human-labelled alignment, so this is a sanity check only.

Auto language detection: on the 28 FLEURS test clips (2 per language, 14 languages) shipped in the Cohere repo, auto output matched explicit-language output on 27 of 28 clips for both models. The one difference each was punctuation or numeral style. mlx-audio does not return a detected-language label. Hindi is not one of the 14 supported languages, so I did not test it.

## Cohere's claims (not measured here)

From the Cohere model card, Cohere's own runs and published leaderboards: Open ASR Leaderboard 9-set English WER 4.97 (2B) and 5.77 (Nano). FLEURS 14 languages 2.99 (2B) and 4.51 (Nano). vLLM on one H100: 4,310x real time (2B) and 8,120x (Nano). My LibriSpeech slices are a much easier and different test than the leaderboard average, so my WER numbers are not comparable to Cohere's. My speed numbers are single-stream MLX on a Mac mini, not GPU serving.

## Caveats

- mlx-audio runs Cohere greedy, one clip at a time, with no batching. mlx-whisper is also single-stream.
- The audio is clean read speech. Real recordings with noise, music or crosstalk will differ. test-other is a harder slice, not a true noisy or accented set.
- Some speed runs had a slow first run. A background app was running. Medians were used.
- The 4-bit builds are third-party. The 2B 4-bit matched bf16 quality here.
- Only 200 utterances per set, so WER differences under about 0.3 points are noise.

## Credit

Credit to Cohere and Cohere Labs for Cohere Transcribe 2 and Transcribe 2 Nano, and to [@Prince_Canuma](https://x.com/Prince_Canuma) for mlx-audio. Thanks to mlx-community and nativ-community for the MLX conversions. Measurements: CC BY 4.0, attribution Pratik Gandhi.
