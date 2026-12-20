---
name: youtube-highlight-clipper
description: Use when someone gives a YouTube, podcast, X Space or stream link and wants it cut into short highlight clips. Optional burned-in captions, a title, a watermark, an avatar, and optional TTS voice-over. Works with Muse, Grok Bot, Claude, Codex, and other coding agents.
---

# YouTube highlight clipper

Turn a long video (YouTube, podcast, livestream replay, X Space or broadcast) into short, punchy highlight clips ready to post.

Respect copyright: only clip content you have rights to, or use short excerpts as fair-use commentary.

## 0. Collect the brief (ask only what's missing)

- **Source link(s)** and optional **timestamps** or a list of "best moments" (for example the creator's own review points).
- **Platform/format:** horizontal 1920×1080 (X, YouTube) or vertical 1080×1920 (Reels, Shorts, TikTok).
- **Watermark:** `{YOUR_HANDLE}` (text, top right). Optional avatar `{YOUR_PFP}` (image, bottom left, thin white frame).
- **Language** for captions and any voice-over.
- **Voice-over:** none by default, or any TTS tool the user already has. **Captions:** on or off.
- Clip count and target length (default 30–90 s each).

Do not invent a handle, logo, or voice. If those are missing and the user wants them, ask.

## 1. Download and inspect

```bash
yt-dlp -f "bv*[height<=1080]+ba/b" --merge-output-format mp4 -o source.mp4 "<URL>"
ffprobe -v error -show_entries format=duration -of csv=p=0 source.mp4
```

If the link is unavailable or members-only, stop and ask for a file upload.

## 2. Transcribe

Use a local Whisper model (no paid API needed):

```bash
pip install -U openai-whisper   # or faster-whisper
whisper source.mp4 --model small --language <lang> --output_format json --word_timestamps True
```

Keep word-level timestamps; they drive both moment-finding and captions.

## 3. Pick the moments

- If the user gave points or timestamps, map each one to the transcript and find the exact start and end.
- Otherwise score segments for hooks: strong opinions, surprises, laughs, reveals, numbers, conflict.
- Start each clip on a hook (no warm-up). End on a punchline or a complete thought.
- **Verify visually:** export a contact sheet (`ffmpeg -vf "fps=1/2,scale=320:-1,tile=6x5"`) and check that the frames match what the transcript claims. Cut out overlays such as unrelated app windows, private info or explicit content (blur when in doubt).
- Never claim something happens in the footage that you didn't verify. Tell the user when the moment they asked for isn't there or sits at a different timestamp.

## 4. Render each clip (ffmpeg)

Layout, horizontal (1920×1080):

- Video scaled to fill the frame (blurred background padding if the aspect ratio differs).
- **Title** (optional) at the top, 2–6 words, bold (Anton or Montserrat Black), white with a dark outline.
- **Captions** (optional) at the bottom, 2–5 words per line, highlighted words in an accent color, generated as an ASS file from the word timestamps.
- **Watermark:** `{YOUR_HANDLE}` top right at about 60% opacity.
- Optional **avatar** `{YOUR_PFP}` bottom left in a thin white frame. Place it so it does not cover important HUD or UI.

Layout, vertical (1080×1920):

- Put the video in the middle third, with the title above and captions below.
- Same watermark and avatar rules; keep text inside safe margins (away from phone UI).

Export: H.264 High, yuv420p, 30 fps, AAC 48 kHz 192 kbps, `-movflags +faststart`. Keep the loudness around −14 to −16 LUFS (`loudnorm`).

## 5. Optional voice-over (any TTS)

Voice-over is optional. Use it only when the user asks, and only with a TTS tool or voice they already have (local or their own API). Never switch providers or voices silently, and never hard-code a third-party voice ID in a shared skill.

1. Write a short script per clip: hook line, 1–3 commentary lines, punchline. Match the creator's tone and language, and keep each line under about 15 words.
2. Generate one audio file per line (easier retries; respects rate limits). Put emotion tags such as `[excited]` or `[shocked]` inline if the model supports them. Don't send a separate "style" prompt that might get read aloud.
3. Place lines in the gaps or over less important game or talk audio. Duck the original audio to about 20–25% under the voice (`sidechaincompress` or `volume` keyframes).
4. If the provider has rate or daily limits, queue and resume instead of failing.

## 6. QA before delivering

- Watch or skim every clip: check audio sync, captions vs. speech, text inside safe margins, no leftover overlays, watermark present if requested.
- Check `ffprobe` shows the right resolution, fps and duration.
- Name files `clip_<n>_<slug>.mp4`. Deliver each with a one-line description and a suggested post caption.

## 7. Report

List each clip: its title, its length, the source timestamps used, and anything you couldn't find or had to change.
