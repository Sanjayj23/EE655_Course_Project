# Notebook Guide

## 01_scoreboard_ocr_pipeline.ipynb

Focus:

- YOLO-based scoreboard detection
- EasyOCR-based score reading
- score parsing and rule validation
- highlight event extraction from score changes

This notebook represents the vision/OCR side of the system.

## 02_audio_transcript_highlight_pipeline.ipynb

Focus:

- audio loudness based highlight detection
- transcript generation with Whisper
- integration-oriented processing logic

This notebook maps to the audio and commentary stages described in the presentation and report.

## 03_optical_flow_fallback_experiment.ipynb

Focus:

- optical flow motion analysis
- fallback event detection
- evaluation of motion intensity as an auxiliary cue

This is best treated as an explored alternative rather than the final production method.

## 04_youtube_most_replayed_baseline.ipynb

Focus:

- extracting highlight candidates from YouTube heatmap SVG data
- mapping replay intensity to timestamps
- clip extraction from top replay peaks

This is a clever baseline but depends on a brittle platform-specific signal.
