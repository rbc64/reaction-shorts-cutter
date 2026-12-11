---
name: reaction-shorts-cutter
description: Cut a long reaction or commentary video into vertical shorts (1080x1920) in a set layout, as equal parts or story-driven picks, keeping the host's commentary.
---

# Reaction Shorts Cutter

Turns one long reaction/commentary video (a host reacting to a clip, court call, podcast etc.) into vertical shorts.

## What to ask first (only if not already given)
1. The source video (a file, or a link to download with yt-dlp).
2. **Type**: 1 (host in a small red-bordered box at the top) or 2 (host full screen, clip as a band). See `references/shorts-formats.md`.
3. **Style**: lazy (equal parts) or detailed storytelling (a few hand-picked stories).
4. The title text for the opening card (line 1 white, line 2 red).

## Tools
- **FFmpeg** for cutting, cropping, overlays and encoding (use `h264_nvenc` when an Nvidia GPU is present, otherwise `libx264`).
- **faster-whisper** (or Whisper) for a word-timed transcript.
- **yt-dlp** to download the source if the user gives a link.
- Optional: **Remotion** for title cards and motion graphics.
If any are missing, follow `references/setup.md`.

## Workflow
1. Put the source in `raw/`. Never modify or delete files there; work on copies in `work/`.
2. Transcribe with word timestamps → `work/<name>.json`.
3. Find and **remove ad/sponsor reads**. They are never used in any short.
4. Plan the shorts:
   - **Lazy**: split the remaining video into consecutive equal parts of 2:50 (170 s), in order, numbered pt.01, pt.02… Same title on every part; only the part number changes.
   - **Detailed storytelling**: read the transcript and pick a few stories (often about 3 per video). Each runs setup → key facts/highlight → heated moment → climax, and may pull pieces from different points in the video. Every short must keep the host's reactions next to the moments. Keep each under 3 minutes.
5. **Show the plan with timestamps and a one-line reason per short, and wait for approval before cutting.**
6. Build each short in the chosen layout (`references/shorts-formats.md`). Keep about 0.08 s padding on cuts so words aren't clipped.
7. Render to `output/<name>-ptNN-v1.mp4`: 1080x1920, 30 fps, H.264 + AAC. When asked, also export a Premiere Pro–importable timeline (FCP XML) for each short.
8. Change requests → new version (`-v2`, `-v3`…); never overwrite earlier versions.

## House rules
- No star/sparkle decorations in graphics.
- Render → check → fix rounds: 10 at most.
- Use reference videos for inspiration only (pacing, layout, colours); never copy their footage, music or graphics.
