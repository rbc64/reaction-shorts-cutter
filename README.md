# Reaction Shorts Cutter (Claude skill)

A Claude skill that cuts a long reaction or commentary video into vertical shorts (1080x1920): equal 2:50 parts ("lazy") or a few story-driven shorts ("detailed storytelling"), always keeping the host's commentary.

**New here? Follow the [Quick start](QUICKSTART.md): running in about 10 minutes.**

## Install in Claude (web or desktop app)

1. Download **[reaction-shorts-cutter.skill](reaction-shorts-cutter.skill)** (click it, then the download button).
2. In Claude, open **Settings** and turn on **code execution** (skills need it).
3. Go to **Customize → Skills**, click **+ Add / Upload**, and choose the file you downloaded.
4. Make sure the skill is switched on, then start a chat: *"Cut this video into shorts, type 2, lazy style."*

## Install in Claude Code

Copy the `reaction-shorts-cutter` folder into `~/.claude/skills/`.

## What's inside

- `reaction-shorts-cutter/SKILL.md` – the workflow
- `reaction-shorts-cutter/references/shorts-formats.md` – the two layouts and two styles
- `reaction-shorts-cutter/references/setup.md` – installing FFmpeg, Whisper and yt-dlp
