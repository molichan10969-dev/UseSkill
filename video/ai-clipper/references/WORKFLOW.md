# Workflow

A practical pipeline your agent can follow after you attach `SKILL.md` or paste `PROMPT.md`. Swap tools if you already have a preferred setup; the order stays the same.

Respect copyright: only clip content you have rights to, or use short excerpts as fair-use commentary.

## 1. Download

```bash
yt-dlp -f "bv*[height<=1080]+ba/b" --merge-output-format mp4 -o source.mp4 "<URL>"
ffprobe -v error -show_entries format=duration:stream=codec_name,width,height,r_frame_rate,sample_rate -of default=nw=1 source.mp4
```

If the video is members-only, region-locked, or otherwise unavailable, stop and ask for a file upload instead of trying workarounds.

Keep the source file until every clip has passed QA. Work in a project folder you can delete later (for example `clips/` and `renders/`).

## 2. Transcript

Use a local Whisper model so you don't need a paid speech API:

```bash
pip install -U openai-whisper   # or: pip install faster-whisper
whisper source.mp4 --model small --language <lang> --output_format json --word_timestamps True
```

Prefer word-level timestamps. They drive both moment-finding and burned-in captions. If a backend fails to decode the audio (some Python builds have a broken media decoder), extract WAV with ffmpeg first, then transcribe the WAV.

## 3. Pick highlights

- If the user listed moments or timestamps, map each one to the transcript and lock start / end on complete sentences.
- If not, score segments for hooks: strong opinions, surprises, laughs, reveals, numbers, conflict, or a clean payoff.
- Start on a hook (no warm-up). End on a punchline or a finished thought. Typical length is 30–90 seconds unless the user said otherwise.
- Verify visually before you cut. A contact sheet helps:

```bash
ffmpeg -i source.mp4 -vf "fps=1/2,scale=320:-1,tile=6x5" -frames:v 1 contact_sheet.jpg
```

Watch the candidate window when something looks off. Drop or trim overlays such as unrelated app windows, private information, or explicit content (blur when in doubt).

Never invent a moment that isn't in the footage. If the requested beat isn't there, or it sits at a different timestamp, tell the user.

## 4. Cut

Extract each window first, then composite. Example (re-encode so later filters are clean):

```bash
ffmpeg -ss <START> -to <END> -i source.mp4 -c:v libx264 -preset fast -crf 18 -c:a aac -ar 48000 clip_raw.mp4
```

Use precise start/end from the transcript, not rounded guesses.

## 5. Captions, title, watermark (all optional)

Do these only when the user asked for them.

- **Title:** 2–6 punchy words at the top, bold (Anton or Montserrat Black work well), white with a dark outline.
- **Captions:** build an ASS file from word timestamps. 2–5 words per line, key words in an accent color, placed at the bottom (horizontal) or under the video (vertical). Keep text inside safe margins so phone UI doesn't cover it.
- **Watermark text:** `{YOUR_HANDLE}`, usually top right, about 60% opacity. Don't hard-code someone else's handle.
- **Avatar:** `{YOUR_PFP}`, usually bottom left, in a thin white frame (a few pixels of padding). Place it so it does not cover important HUD, minimap, or faces. If you loop a still image over video, use `overlay=...:shortest=1` and set a duration, or ffmpeg can run forever.

Horizontal layout (1920×1080): video fills the frame; use a blurred background if the source aspect ratio differs.

Vertical layout (1080×1920): put the video in the middle third, title above, captions below.

## 6. Optional voice-over

Voice-over is off unless the user asks. Use any TTS they already have (local or their own API). Don't silently switch providers or voices, and don't bake a third-party voice ID into a shared skill.

- Write a short script per clip: hook, 1–3 commentary lines, punchline. Match the creator's tone and language. Keep lines short.
- Generate one audio file per line so retries are cheap.
- Place lines in gaps or over less important source audio. Duck the original track to about 20–25% under the voice.
- If the TTS tool has rate limits, queue and resume instead of failing the whole job.

## 7. Loudness and export

Target about −14 to −16 LUFS, true peak under 0 dBFS. Measure first:

```bash
ffmpeg -i clip.mp4 -af loudnorm=print_format=json -f null -
```

If the source is already close, a light `loudnorm` is enough. If it is very quiet (common on gameplay and some streams), run two-pass `loudnorm` and, if needed, a limiter so the peak stays safe.

Export specs for both **horizontal X** and **vertical Reels / Shorts / TikTok**:

| | Horizontal | Vertical |
| --- | --- | --- |
| Resolution | 1920×1080 | 1080×1920 |
| Frame rate | 30 fps | 30 fps |
| Video | H.264 High, yuv420p | same |
| Audio | AAC 48 kHz, ~192 kbps | same |
| Flags | `-movflags +faststart` | same |
| Loudness | −14 to −16 LUFS | same |

Example:

```bash
ffmpeg -i clip_composed.mp4 \
  -c:v libx264 -preset medium -crf 18 -profile:v high -pix_fmt yuv420p -r 30 \
  -c:a aac -ar 48000 -b:a 192k \
  -movflags +faststart \
  clip_1_slug.mp4
```

## 8. QA and delivery

- Confirm resolution, fps, duration, and audio with `ffprobe`.
- Skim every clip: sync, captions vs. speech, safe margins, no leftover overlays, watermark present if requested.
- Name files `clip_<n>_<slug>.mp4`.
- Hand back each file with a one-line description, the source timestamps, and a suggested post caption.
