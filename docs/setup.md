# Setup Notes

## Environment

The notebooks appear to have been developed in a Kaggle-style environment with GPU support.

Typical dependencies used across the project:

- `ultralytics`
- `easyocr`
- `opencv-python-headless`
- `numpy`
- `pandas`
- `scipy`
- `soundfile`
- `faster-whisper`
- `moviepy`

## External Tools

The full pipeline also references:

- FFmpeg / ffprobe
- Gemini APIs for commentary verification
- Whisper for transcription

## Important Paths

The notebook paths currently reference Kaggle input folders. Before rerunning the notebooks, update:

- model weight paths
- video file paths
- output directories
- API keys and secrets handling

## Practical Advice

- Keep the notebooks as research artifacts.
- If you later want a stronger GitHub repo, convert the stable parts into `.py` modules under `src/`.
- Do not commit API keys, secret tokens, or private data.
