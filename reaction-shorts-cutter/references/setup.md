# One-time setup

Check first: `ffmpeg -version`, `yt-dlp --version`, `python --version`, `node -v`, `nvidia-smi`. Install only what's missing.

Windows:
- FFmpeg: `winget install --id Gyan.FFmpeg -e`
- yt-dlp: `winget install --id yt-dlp.yt-dlp -e`
- Python 3.12: `winget install --id Python.Python.3.12 -e`
- Node.js LTS (only for Remotion): `winget install --id OpenJS.NodeJS.LTS -e`

Mac: `brew install ffmpeg yt-dlp python node`

Then: `pip install faster-whisper` (add `nvidia-cublas-cu12 nvidia-cudnn-cu12` on Nvidia GPUs; use model `large-v3` on GPU, `small` on CPU).

Working folders: `raw/`, `work/`, `output/`, `references/`.

In Claude chat (no local PC), the sandbox already has FFmpeg and Python; upload the source video directly since YouTube downloads may be blocked there.
