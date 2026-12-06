# ActionCam MCP Studio — Desktop UI & YouTube User Guide

Follow this visual walkthrough to run the **ActionCam MCP Studio** Desktop UI, apply DJI Osmo Action 4 LUTs, mix audio, and export complete YouTube packages.

---

## Step 1: Launch the Desktop UI

```powershell
python run.py desktop   # Opens standalone Desktop UI window
python run.py server    # Starts HTTP server at http://127.0.0.1:8765/
python run.py status    # Checks DaVinci Resolve Studio 21 connection
```

Check the top-center status pill for **Connected** and click **User Guide** in the top-right header for the in-app `guide.html` reference.

![Desktop UI — Media Ingest & Bins](images/ui-01-ingest.png)

---

## Step 2: Camera Presets & D-Log M LUTs

Select **DJI Action 4 D-Log M** (`dji_action4_dlog_m`) to map 10-bit flat footage to Rec.709 using `DJI/DJI OSMO Action 4 D-Log M to Rec.709 V1.cube` plus optional CDL brightness/warmth adjustments.

![Desktop UI — Camera & LUTs](images/ui-02-presets.png)

---

## Step 3: Audio Mixing (`ACTIONCAM_SOUNDS_DIR`)

`AudioEngine` scans `actioncam_mcp/assets/sounds/` (or `ACTIONCAM_SOUNDS_DIR`) and categorizes ambience, whooshes, impacts, chimes, and BGM onto Fairlight tracks `A1`–`A3`.

![Desktop UI — Audio & Sound FX](images/ui-03-sound.png)

---

## Step 4: Deliver & YouTube Export Package

`ExportManager` classifies renders into platform folders (`exports/YouTube/`, `exports/Reels_Shorts/`, `exports/Master/`, `exports/Web_Preview/`). `YouTubePublisher.prepare_youtube_package()` creates a dedicated gitignored package folder containing:
- `<video_stem>.mp4`
- `<video_stem>_thumbnail.png`
- `<video_stem>.srt` (captions)
- `title.txt` & `<video_stem>.youtube.json` (SEO metadata & chapters)

![Desktop UI — Deliver & Export](images/ui-04-export.png)

---

## Step 5: Built-In In-App User Guide (`guide.html`)

![Desktop UI — Built-in User Guide Page](images/ui-05-user-guide.png)
