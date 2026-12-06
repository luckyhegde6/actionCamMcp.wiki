# DaVinci Resolve Studio 21 — Skill & Automation Guide

This guide documents the exact rules, scripting API patterns, color pipeline, and hardware guardrails for automating **DaVinci Resolve Studio 21.x** with **ActionCam MCP Studio**.

![DaVinci Resolve Studio Edit Page](images/davinci-resolve-edit-page.jpg)

---

## 1. Prerequisites & License Gate

- **DaVinci Resolve Studio (19.1+ / 21.x)** is required for external process scripting (`dvr.scriptapp("Resolve")`). The Free edition returns `None` from external processes.
- In DaVinci Resolve Studio:
  1. Open **Preferences > System > General**.
  2. Set **External scripting using** to **Local**.
  3. Click **Save** and restart Resolve if changed.

### Windows Environment Variables
```powershell
$env:RESOLVE_SCRIPT_API = "C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting"
$env:RESOLVE_SCRIPT_LIB = "C:\Program Files\Blackmagic Design\DaVinci Resolve\fusionscript.dll"
```
`ResolveClient` (`actioncam_mcp/core/resolve_client.py`) automatically prepends `C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting\Modules` to `sys.path` so sandbox or system `PYTHONPATH` overrides never shadow `DaVinciResolveScript`.

---

## 2. Critical Resolve 21.2 Scripting Rules

1. **Clear Both Video & Audio Tracks Before Rebuilding**:
   `AppendToTimeline()` appends after the latest item on **any** track. Clearing only `video` track 1 leaves orphan audio clips that push newly appended video clips downstream. Always call `ResolveClient.clear_timeline_tracks(tl)`.
2. **Relative LUT Paths Only**:
   `TimelineItem.SetLUT(1, abs_path)` returns `False`. Use paths relative to Resolve's `Support/LUT/` directory via `ResolveClient.normalize_lut_path()`:
   ```python
   item.SetLUT(1, "DJI/DJI OSMO Action 4 D-Log M to Rec.709 V1.cube")
   ```
3. **Speed Warp Integer Enums**:
   Display strings fail in Resolve 21.2. Use integer enums via `ResolveClient.apply_studio_speed_warp(item)`:
   - `RetimeProcess = 3` (Optical Flow)
   - `MotionEstimation = 4` (Speed Warp)
4. **CDL Color Grading (`SetCDL`)**:
   Combine the technical D-Log M LUT with `SetCDL({"NodeIndex": "1", "Slope": ..., "Offset": ..., "Power": ..., "Saturation": ...})` to lift brightness or warm sunrise tones while preserving the natural look.
5. **Fusion `Text+` Intro/Outro Titles**:
   `ResolveClient.insert_fusion_text_plus(tl, text)` inserts `"Text+"`, reads `GetFusionCompByIndex(1)`, and updates `TextPlus` `StyledText`.
6. **Watermarks & Editing Considerations**:
   Apply assets in order: `watermarks_logos` (Track `V2`, `Opacity=85.0`) → `texts_titles` → `images_overlays` → `videos_clips` → `audios_sfx`.

![DJI Action 4 Pro Mode Settings](images/dji-action-4-pro-mode-screen.jpg)

---

## 3. Hardware Rules (4 GB VRAM / GTX 1650)

- Edit in **1920×1080 HD** with **Timeline Proxy Resolution: Half**.
- Avoid heavy 3D Fusion particle trees during unattended automation runs.
- Always poll `GetRenderJobStatus(job_id)` until `JobStatus == "Complete"`.
