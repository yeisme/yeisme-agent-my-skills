---
name: video-breakdown
description: Lightweight native-multimodal video breakdown for MuWeave (M4 trend-remix & director study). Anchors AGY/Gemini native video reading to deterministic ffmpeg scene cuts and outputs a strict beat-blueprint.v1.json + reference keyframes without running a heavy backend service.
---

# Video Breakdown (Native Multimodal + Deterministic FFmpeg)

Use this skill when analyzing a reference short drama / comic drama video for **MuWeave M4 (贴边改 / 爆款二创)** or director rhythm study. It replaces the retired heavy `agent/anatomia` microservice.

## Workflow (2 Steps)

### Step 1: Deterministic FFmpeg Pre-Anchor (Zero Hallucinated Timecodes)
Run `scripts/video-prep.mjs` on the target video to extract exact physical scene cuts (`start_ms`/`end_ms`) and midpoint keyframe PNGs:

```bash
node scripts/video-prep.mjs /path/to/reference.mp4 --out ./breakdown-out --threshold 0.30 --extract-audio --json
```

This produces:
- `./breakdown-out/prep-manifest.json` (exact `shot_id`, `start_ms`, `end_ms`, `duration_ms`, `aspect_ratio`)
- `./breakdown-out/keyframes/shot_001.png` ... (ready for `Eikona` visual reference)
- `./breakdown-out/audio.mp3` (optional audio reference for `Sonora`)

### Step 2: Native Video Analysis with Strict Schema Output
Read **both** the original video file (via native video input) and `./breakdown-out/prep-manifest.json`, then write `./breakdown-out/beat-blueprint.json` strictly conforming to `docs/contracts/beat-blueprint.schema.json`:

1. **Preserve exact timecodes**: Copy every `shot_id`, `start_ms`, `end_ms`, and `keyframe_path` verbatim from `prep-manifest.json`. Do not invent or drift timestamps.
2. **Annotate every shot**: Fill `shot_size` (`ECU/CU/MCU/MS/MLS/WS/EWS/INSERT`), `camera_move`, `visual_action`, `audio_cue`, `dialogue_word_count`, `emotion_score` (1–10), and `is_hook_or_twist`.
3. **Abstract `beats[]` for M4 compliance**: Group shots into 10–20s dramatic beats. **NEVER copy source character names, brand names, or verbatim source dialogue into `beats[]`**—capture only structural `conflict_type`, `information_gap`, `emotional_turn`, and `pacing_note` so `Auctra` can inject a brand-new original setting safely.
4. **Extract `style_dna`**: Capture dominant `color_palette`, `lighting_style`, `editing_rhythm`, and `bgm_shifts`.

### Long Video Guard (> 3 minutes)
For videos longer than 180 seconds, slice into 90-second segments with 5-second overlap via `ffmpeg`, analyze each segment against its `prep-manifest.json`, and merge `shots[]` and `beats[]` into one `beat-blueprint.json`.
