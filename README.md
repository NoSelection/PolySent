# PolySent

**Multilingual video sentiment analysis and translation**

[Open the notebook with saved results](pipeline.ipynb) to follow Rita Pierson’s TED talk [*Every kid needs a champion*](https://www.youtube.com/watch?v=SFnMTHhKdkw) from spoken English to bilingual subtitles. Each cue contains the English text, a Turkish translation and a sentiment label.

![Sentiment estimates over the talk, with a dip around the example of a low grade and a positive closing passage](docs/sentiment.png)

Each dot represents one sentence. Its height is the predicted probability of positive sentiment minus the probability of negative sentiment. The line averages up to five neighboring sentences.

## From 105 sentences to 119 subtitle cues

1. **Transcribe.** [Whisper Medium](https://huggingface.co/openai/whisper-medium) decodes the audio with greedy search. The notebook removes consecutive repeats and uses punctuation to group timestamped fragments into sentences.
2. **Classify.** [BERT Base Uncased](https://huggingface.co/google-bert/bert-base-uncased) assigns each English sentence a label. On the talk, it predicted 24 negative, 50 neutral and 31 positive sentences.
3. **Translate.** [MADLAD-400](https://huggingface.co/google/madlad400-3b-mt) translates each sentence into Turkish using four beams. The notebook compares translating a whole sentence with translating its fragments separately.
4. **Time the subtitles.** Five long sentences are split for readability after translation. Each resulting cue keeps the original label. The notebook checks timing, overlap and whether the cues reconstruct both texts.

## Evaluation

| Task | Test set | Saved result |
| --- | --- | --- |
| Sentiment | [TweetEval](https://huggingface.co/datasets/cardiffnlp/tweet_eval) · 12,284 tweets | 70.47% accuracy · 70.24% macro-F1 |
| English → Turkish | [OPUS-100](https://huggingface.co/datasets/Helsinki-NLP/opus-100) · 2,000 pairs | 19.33 BLEU · 45.15 chrF++ |

Of four BERT runs, run B achieved the highest validation macro-F1 (73.86%) at step 3,150 with a learning rate of 1.5 × 10⁻⁵ and no class weighting. For translation, four beams improved validation BLEU from 18.51 to 19.05 over greedy decoding. The original OPUS-100 splits share 30 test rows with validation, representing 14 distinct pairs.

The talk has no human sentiment labels or reference transcript for scoring. A model trained on tweets can miss a speaker’s intent. For example, BERT labeled a passage about the lasting impact of the speaker’s mother as negative. The notebook explores this example, sarcasm and translation errors involving idioms.

## Run locally

You can read the saved results on GitHub without running the models. The full experiment uses Python 3.13, an NVIDIA GPU with BF16 support and at least 12 GB of VRAM, and roughly 20 GB of free disk space for data, models and checkpoints. Allow extra space for the Python environment. Install FFmpeg and ffprobe on your PATH or place them in `bin/`.

From the repository root in Windows PowerShell, create an environment and install the CUDA build of PyTorch first.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cu128
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab pipeline.ipynb
```

Run the cells in order. The first run downloads the media, datasets and pretrained models, then trains BERT. Subsequent runs reuse `models/bert-sentiment/` if present. Training results may vary slightly. If the video download breaks, try updating `yt-dlp` in the environment.

Open `data/video.mp4` with `data/video.srt` in a subtitle-capable player. The notebook also writes `output.srt` and `sentiment.png` at the repository root.

**Using another video** requires fresh media files. The download cell reuses `data/audio.wav` and `data/video.mp4` by filename, so move existing media aside before changing `video_url`. Seven manual timing corrections and the five subtitle splits are specific to Pierson’s talk. Review those timings and update the sentence examples for a new recording.

## Project background

PolySent began as a term project for ITEC 562, Natural Language Processing.
