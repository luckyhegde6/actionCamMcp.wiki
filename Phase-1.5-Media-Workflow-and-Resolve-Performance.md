# Phase 1.5 — Media Workflow and Resolve Performance

A disciplined media ingest and proxy workflow keeps **DaVinci Resolve Studio 21** fast and responsive on mid-range GPUs (like an **NVIDIA GTX 1650 4 GB VRAM** with 16 GB RAM).

![SanDisk Extreme 128GB microSD Workflow](images/sandisk-extreme-128gb.png)

---

## 1. Automated Metadata & Bin Organization
`MediaOrganizer` (`actioncam_mcp/core/media_organizer.py`) parses ISO BMFF MP4 headers in pure Python to classify footage before Resolve import:
- **`01 Raw Footage/SlowMo 100fps`** — 60/100/120 fps action clips
- **`01 Raw Footage/Realtime 24-50fps`** — 24/25/30/50 fps clips
- **`02 Stills and DNG`** — JPG and DNG photos
- **`03 Audio & SFX`** — Music, ambience, and sweeps from `$ACTIONCAM_SOUNDS_DIR`
- **`05 VFX & Titles`** — Watermarks (`$ACTIONCAM_WATERMARKS_DIR`) & `Text+` comps

## 2. Previews, Proxies & GTX 1650 (4 GB VRAM) Tuning
- **Timeline Proxy Resolution**: Set **Playback → Timeline Proxy Resolution → Half** (or **Quarter**) while cutting 100 fps timelines.
- **Generated Proxy Media**: Right-click heavy 4K H.265 clips → **Generate Proxy Media** (DNxHR LB / ProRes Proxy) when scrubbing stutters.
- **Deliver Page**: Edit comfortably at `1920×1080`, then render to `YouTube - 1080p` or `YouTube - 4K` without timeline recutting.

## 3. Clipping & Quality Checks Before Export
1. **Audio Check**: Strip noisy camera/bus audio (`clear_audio_only`) on ambient/travel timelines and verify Fairlight meters stay below `-1.0 dBTP` (no red clipping).
2. **Track Sync Guard**: Always clear **both** `video` and `audio` tracks (`ResolveClient.clear_timeline_tracks()`) before rebuilding so orphan audio never pushes video downstream.
3. **Final Watch-Through**: Verify the rendered `.mp4`, `_thumbnail.png`, `.srt` captions, and `title.txt` inside `exports/YouTube/<video_stem>/`.

![DaVinci Resolve Edit Page](images/davinci-resolve-edit-page.jpg)
