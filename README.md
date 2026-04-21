# Automatic Cricket Highlight Generation

Automatic cricket highlight generation using a multimodal, interpretable pipeline that combines scoreboard OCR, audio excitement analysis, transcript understanding, and clip extraction.

This repository packages the materials from the project presentation and report into a GitHub-ready structure:

- final presentation
- final report
- renamed notebooks
- project summary
- results and interpretation
- setup notes

## Project Overview

Cricket matches are long, and highlight moments are hard to detect from a single signal. A boundary or wicket may not be visually obvious in the first few frames, crowd noise is noisy and biased, and commentary alone can be delayed or repetitive.

To address this, the project uses a layered `sensor -> brain -> scalpel` design:

1. `Sensor 0: Scene Detection`
   Uses HSV histogram differences to find scene boundaries and support cleaner clip cutting.
2. `Sensor 1: Scoreboard OCR`
   Detects the scoreboard with YOLO, reads score text with EasyOCR, and validates score changes using cricket-specific rules.
3. `Sensor 2: Audio Excitement Analysis`
   Detects crowd excitement using robust acoustic features such as RMS, spectral flux, centroid, crest factor, and delta loudness.
4. `Brain: Commentary Verification`
   Uses Whisper transcription plus Gemini-based screening and verification on targeted regions of interest.
5. `Scalpel: Clip Extraction`
   Anchors events to audio peaks, snaps to scene boundaries, merges overlaps, and exports the final highlight clips with FFmpeg.

## Repository Structure

```text
automatic-cricket-highlight-generation/
├── README.md
├── .gitignore
├── LICENSE
├── requirements.txt
├── docs/
│   ├── setup.md
│   └── notebook_guide.md
├── notebooks/
│   ├── 01_scoreboard_ocr_pipeline.ipynb
│   ├── 02_audio_transcript_highlight_pipeline.ipynb
│   ├── 03_optical_flow_fallback_experiment.ipynb
│   └── 04_youtube_most_replayed_baseline.ipynb
├── presentation/
│   └── Automatic-Cricket-Highlight-Generation.pptx
├── report/
│   └── Report_EE655_Group_34_eb30b372-30a9-4394-ab4e-ab86fb40d943.pdf
├── results/
│   └── results_summary.md
└── data/
    └── README.md
```

## Methods

### 1. Scoreboard OCR Pipeline

- YOLO-based scoreboard detection
- OCR preprocessing with upscaling and Otsu thresholding
- EasyOCR text extraction
- persistence filtering across consecutive frames
- rule-based validation of run and wicket deltas

This module identifies semantically meaningful events such as:

- `Four`
- `Six`
- `Wicket`
- `New Innings`

### 2. Audio Excitement Detection

The audio module uses a robust z-score based detector instead of a simple mean-standard deviation pipeline. This makes it more stable under heavy-tailed crowd reactions.

Features described in the presentation/report:

- dB-RMS
- spectral flux
- delta loudness
- spectral centroid
- crest factor

It supports:

- peak detection for sharp crowd spikes
- sustained region detection for longer celebrations

### 3. Commentary + LLM Verification

The project uses:

- Whisper for ASR
- Gemini Flash for cheap screening
- Gemini Pro for structured event verification

Instead of processing an entire match transcript end-to-end, the pipeline constructs targeted regions of interest around OCR events and important commentary keywords. This reduces cost and duplication while improving event grounding.

### 4. Clip Extraction

Final timestamps are refined by:

- anchoring to nearby audio peaks
- snapping to stable scene boundaries
- applying event-specific pre/post padding
- exporting with FFmpeg

## Key Results

Reported final metrics on the ENG vs IND T20 full-match evaluation:

- `Precision: 93.4%`
- `Recall: 79.2%`
- `F1-score: 85.7%`
- `Mean alignment error: 5.8 seconds`

The presentation reports strong class-wise performance, especially for boundaries:

- Sixes: `F1 93.0%`
- Fours: `F1 94.6%`
- Wickets: `F1 85.7%`
- DRS / dropped catches: `F1 64.0%`

The report also documents explored alternatives:

- YouTube `most replayed` heatmap baseline
- dense optical flow fallback
- scoreboard-only baseline

These were useful experiments but were not selected as the final primary method because they were either brittle, noisy, or incomplete.

More detail is in [results/results_summary.md](/C:/Users/jkail/Documents/Codex/2026-04-22-files-mentioned-by-the-user-sanjaycv/automatic-cricket-highlight-generation/results/results_summary.md).

## Renamed Notebooks

The original notebooks were renamed to make the repo cleaner and easier to understand:

- `score-new (3).ipynb` -> `01_scoreboard_ocr_pipeline.ipynb`
- `fork-of-kuldip-corrected (1).ipynb` -> `02_audio_transcript_highlight_pipeline.ipynb`
- `optical-flow-implementation.ipynb` -> `03_optical_flow_fallback_experiment.ipynb`
- `most_replayed.ipynb` -> `04_youtube_most_replayed_baseline.ipynb`

## Setup

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebooks in order depending on what you want to inspect:

1. scoreboard OCR pipeline
2. audio/transcript pipeline
3. optical flow fallback experiment
4. YouTube most-replayed baseline

Additional notes are in [docs/setup.md](/C:/Users/jkail/Documents/Codex/2026-04-22-files-mentioned-by-the-user-sanjaycv/automatic-cricket-highlight-generation/docs/setup.md).

## Notes for Recruiters / Reviewers

- This project emphasizes interpretability rather than end-to-end black-box training.
- The pipeline was designed to work without large-scale labeled cricket datasets.
- The repository includes explored baselines and failure cases, which shows the full engineering process instead of only the final result.

