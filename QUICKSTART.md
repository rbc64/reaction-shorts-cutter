# Quick start: your first shorts in about 10 minutes

This gets the Reaction Shorts Cutter skill running in the normal Claude app (web or desktop), free plan included.

**How it works:** Claude does the cutting in its own cloud workspace, not on your computer. So you don't install Whisper or Python. You only need two small tools on your computer to download the YouTube video and, if needed, make it smaller to upload.

---

## Step 1: Turn on code execution (1 minute)

1. Open Claude (claude.ai or the desktop app).
2. Go to **Settings → Capabilities** and switch on **Code execution and file creation**.

Skills don't run without this.

## Step 2: Add the skill (2 minutes)

1. On this GitHub page, click **reaction-shorts-cutter.skill**, then the **download** button (the arrow icon on the right).
2. In Claude, go to **Customize → Skills**, click **+ Add** (or **Upload skill**) and choose the file.
3. Make sure the skill's switch is **on**.

If you don't see an upload option on the free plan, uploading your own skills may need a paid plan on your account.

## Step 3: Install the download tools (3 minutes)

**Windows:** open **Terminal** (right-click the Start button → Terminal) and run:

```
winget install --id yt-dlp.yt-dlp -e
winget install --id Gyan.FFmpeg -e
```

Then **close the Terminal and open a new one**, so Windows finds the new tools.

**Mac:** install Homebrew from brew.sh if you don't have it, then run:

```
brew install yt-dlp ffmpeg
```

Check it worked: `yt-dlp --version` and `ffmpeg -version` should each print a version.

## Step 4: Download the video (2 minutes)

In the terminal, go to your Desktop and download at 720p (smaller file, still fine for shorts):

```
cd ~/Desktop
yt-dlp -f "bv*[height<=720]+ba/b[height<=720]" --merge-output-format mp4 -o "source.mp4" "PASTE-YOUTUBE-LINK-HERE"
```

You'll find `source.mp4` on your Desktop.

**If Claude says the file is too big to upload,** shrink it:

```
ffmpeg -i source.mp4 -vf scale=-2:720 -c:v libx264 -crf 30 -preset veryfast -c:a aac -b:a 96k source-small.mp4
```

For very long videos, cut out only the part you want first (here, from minute 5 to minute 25):

```
ffmpeg -ss 00:05:00 -to 00:25:00 -i source.mp4 -c copy part.mp4
```

## Step 5: Ask Claude to cut it (2 minutes, then Claude works)

Start a new chat, attach the video and say, for example:

> Use the reaction shorts cutter skill on this video. Type 2, lazy style. Title: "Paternity fraud / in court".

or

> Use the reaction shorts cutter skill. Type 1, detailed storytelling style. Show me the picks first.

- **Type 1:** host in a small red box at the top, clip below.
- **Type 2:** host full screen, the clip as a band across the lower middle.
- **Lazy:** equal 2:50 parts, numbered.
- **Detailed storytelling:** a few hand-picked stories. Claude shows the timestamps first, and cuts once you approve.

Claude sends back the finished MP4s to download.

---

## Good to know

- **Free plan limits:** long videos use a lot of your message allowance. Start with one short or a 10–20 minute section.
- **Downloads happen on your computer.** Claude's workspace can't download from YouTube itself, which is why Step 4 exists.
- **Claude Code users:** you can instead copy the `reaction-shorts-cutter` folder into `~/.claude/skills/` and let Claude Code do everything on your own machine (see `reaction-shorts-cutter/references/setup.md`).
