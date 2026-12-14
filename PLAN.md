# Phonk Clipper — Project Plan

Turn a long video (YouTube download, local file, or own recording) into short,
vertical, caption-burned clips with phonk background music, ready for
Shorts / TikTok / Reels.

**Budget:** $0 software. Runs locally on this machine with free/open tools.
**Owner:** you (operator) + OpenCode agent (builds, runs, and reviews clips).

---

## 1. Goal & Scope

| Item | In scope | Out of scope |
|---|---|---|
| Ingest video | Local file, or `yt-dlp` download (own/permitted content) | Bypassing DRM, scraping paywalled content |
| Clips | Auto highlight detection + manual timestamps | Full-length re-upload |
| Format | Vertical 9:16 (1080x1920), optional 16:9 | Heavy VFX / motion graphics |
| Captions | Word-level burned-in subtitles (ASS/libass), styles: `tiktok`, `clean` | Translation/dubbing (can add later) |
| Audio | Supplied or royalty-free phonk track, ducked under voice, loudness normalized | Generating original music |
| Output | MP4 (H.264/AAC), SRT, clip title/hashtags, optional thumbnail | Uploading/posting (manual or optional API later) |

**Rights rule:** only process videos and music you own, have permission for, or
that are CC/royalty-free licensed. Downloading third-party YouTube videos
breaches YouTube's ToS and risks strikes/claims on monetized channels.

---

## 2. Environment (checked)

| Tool | Status | Notes |
|---|---|---|
| ffmpeg / ffprobe | Installed | Has `libass` (`subtitles`, `ass`), `drawtext`, `loudnorm`, `afade`, `amix` |
| Python 3.14 | Installed | `pip3` available |
| Disk / CPU / RAM | 935 GB free · 12 cores · 11 GB RAM | CPU-only inference; enough for shorts |
| yt-dlp | Missing | Install with `pip3 install --user yt-dlp` |
| faster-whisper | Missing | Install with `pip3 install --user faster-whisper` |
| librosa (beat/energy detection) | Missing | Install with `pip3 install --user librosa soundfile` |
| OpenCV (face/person detection, reframing) | Missing | Install with `pip3 install --user opencv-python` |
| Detection models | To download | Lightweight ONNX face (YuNet) + person (YOLO) models, a few MB, stored in `models/` |
| Node.js | Missing | Not needed |

Setup command (once):

```bash
pip3 install --user yt-dlp faster-whisper librosa soundfile opencv-python
```

---

## 3. Project Layout

```
phonk-clipper/
├── PLAN.md              # this plan
├── pipeline.py          # single CLI entrypoint (to be built)
├── input/               # source videos (user drops files here)
├── music/               # phonk tracks (user supplies or royalty-free)
├── models/              # ONNX face/person detection models (downloaded once)
├── work/                # temp: audio, transcript, frames, ASS files
└── output/              # final clips + SRT + metadata
```

Example run (target CLI):

```bash
python3 pipeline.py input/video.mp4 \
  --format vertical --length 35 --clips 5 \
  --subtitle-style tiktok --lang en \
  --music music/phonk1.mp3 --music-volume 0.30 \
  --watermark "@yourhandle" \
  --out output/
```

No external "harness" is needed. Everything is a plain Python script calling
system ffmpeg, so it is reproducible, debuggable, and can be run by you with
one command or scheduled (cron) later.

---

## 4. Pipeline Stages

1. **Ingest** (`yt-dlp` or local copy) → probe duration/resolution/fps/audio.
2. **Transcribe** — extract 16 kHz mono WAV, run faster-whisper (small/base,
   `word_timestamps=True`) → `work/transcript.json` + `.srt`.
3. **Analyze**
   - Audio: RMS/loudness energy, silence gaps, music beats (librosa).
   - Video: scene changes, sampled frames for visual check.
   - Text: hooks, questions, punchlines, profanity/emphasis keywords.
4. **Plan clips** — score 20–60 s windows; output `work/clips.json`
   (edit decision list: start, end, remove-silences, caption style, track).
   *Human approval step:* you pick/adjust clips from the proposed list.
5. **Cut & reframe**
   - Jump-cut dead air, tighten pacing.
   - Vertical 9:16 smart reframe (face/person tracking, smoothed crop path,
     blurred-background fallback) — see section 4.1.
   - Optional punch-in zooms on beats.
6. **Subtitles** — generate `.ass` with word-by-word highlight (`\k` tags),
   bold uppercase, outline + shadow; burn via ffmpeg `ass=` filter.
7. **Audio**
   - Trim phonk track to clip length, align to cut/beat where possible.
   - Voice over music with auto-ducking (sidechaincompress) at ~25–35%.
   - `loudnorm` to about -14 LUFS (social-platform target).
8. **Export** — H.264 yuv420p, AAC 192k, 1080x1920, faststart; write MP4,
   SRT, and `metadata.txt` (titles, hashtags, source timestamps).
9. **Review loop** — render one sample first; you give notes; adjust style
   presets; batch render the rest.

---

## 4.1 Smart Reframe — How the Subject Stays Centered

The goal: crop 16:9 (or other) footage to 9:16 without chopping off the
speaker's head or jumping randomly between people. The agent does not "watch"
the video; the script tracks the subject with computer-vision detection on
sampled frames and converts that into a smooth, keyframed crop path.

### Step 1 — Sample frames (cheap)
- Grab a frame every ~0.25–0.5 s (2–4 fps) per clip, plus extra frames around
  detected scene cuts. ~100–180 frames for a 45 s clip — seconds on CPU.

### Step 2 — Detect the subject (priority order)
1. **Face detection** — OpenCV YuNet (ONNX) for face boxes + landmarks.
   Lightweight, CPU-friendly, no PyTorch needed.
2. **Person detection** — small YOLO ONNX model, `person` class, when no clear
   face is visible (back turned, wide shot).
3. **Fallback when neither is found:**
   - **Blurred background**: full video centered in 9:16 with blurred
     pillarbox, so nothing important is cut off (default for wide shots,
     gameplay, screen recordings, group scenes).
   - Or plain center crop.
   - Or manual focus point from the user: `--focus x,y`.

### Step 3 — Choose which person (group scenes)
Score candidates each frame:
- **Size** — biggest face/person (closest to camera) normally wins.
- **Continuity** — closer to the previous frame's target; avoids jumping
  between people.
- **Active speaker** — mouth-openness from face landmarks combined with audio
  speech segments; the person whose mouth moves while someone is talking is
  selected.
- **Scene-change reset** — on a cut, tracking resets so the new shot picks its
  own subject.

### Step 4 — Build a smooth crop path
- Convert face center → desired crop `x` offset. Example: 1920×1080 source →
  vertical crop window is 607×1080, then scaled to 1080×1920.
- Clamp offset so the crop never leaves the frame.
- **Smooth** detections: median filter + moving average / Kalman so the camera
  glides instead of jerking.
- **Deadzone**: ignore small head movements; pan only when the subject drifts
  past a margin.
- **Headroom**: place the face near the upper third rather than dead-center.
- Apply via keyframed ffmpeg `sendcmd` crop expressions (fast) or per-frame
  Python processing.

### Step 5 — Safety checks & review
- Low confidence / tiny or occluded face → widen crop or switch to
  blurred-background mode for that section.
- Before a full render, generate a **contact sheet**: sampled frames with the
  computed crop rectangle drawn on them, so both the user and agent can verify
  framing (agent views the images).
- Per-clip overrides: `--focus`, manual timestamps, or `--track face|person|center|blur`.

### Honest limits
- Front-facing talking heads: works very well.
- Multiple people talking over each other, fast cuts, animation, gameplay,
  tiny faces: less reliable → automatic fallback + user review of the first
  sample clip.
- Runtime dependencies: `opencv-python` + small ONNX face/person models (free,
  CPU-friendly, no GPU required).

---

## 5. Inputs Needed From You

- [ ] **Video source:** file in `input/` or link (confirm you have rights).
- [ ] **Format:** vertical 9:16 or 16:9; target clip length (e.g. 20–45 s).
- [ ] **Clip count** and any timestamps you already know you want.
- [ ] **Subtitle style:** language, `tiktok` (bold word-pop) vs `clean`;
      profanity uncensored or bleeped.
- [ ] **Phonk tracks:** files in `music/`, or ask me to pull royalty-free
      tracks (I will note license/credit requirements).
- [ ] **Music volume:** default 30% under voice; full on hook/outro.
- [ ] **Watermark/handle** (optional).
- [ ] **Approval of first sample clip** before batch render.

---

## 6. Milestones

| Phase | Deliverable | Status |
|---|---|---|
| 0. Setup | Install deps, folders, smoke-test ffmpeg + whisper | TODO |
| 1. MVP | Transcribe + burn subtitles + add music + vertical crop on one clip | TODO |
| 2. Style | First sample clip reviewed and tuned (`tiktok` preset) | TODO |
| 3. Automation | Auto-highlight scoring from transcript/audio; batch render | TODO |
| 4. Polish | Face tracking, beat-synced cuts/zooms, thumbnails, metadata | TODO |

### Time estimates (this machine, CPU-only)
- 45 s vertical clip with burned subs: ~1–3 min render.
- Transcription: ~1–5 min for a 10–20 min video with `base`/`small`;
  a 1-hour video can take 10–30+ min (run in background).

---

## 7. Risks / Notes

- **Audio judgement:** the agent cannot literally hear audio; editing choices
  use transcript, loudness/beat analysis, and sampled frames. Human review of
  the sample clip is part of the flow.
- **Music copyright:** use royalty-free/licensed phonk for monetized content;
  trending commercial tracks get Content-ID claimed.
- **Host variance:** not applicable — runs locally, no GPU rental needed.
- **CPU transcription speed:** switch model size via `--model base|small` for
  speed vs accuracy.
