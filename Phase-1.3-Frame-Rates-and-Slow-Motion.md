# Phase 1.3 — Frame Rates and Slow Motion

Choosing the right frame rate on the **DJI Osmo Action 4** controls both motion cadence and how smoothly DaVinci Resolve can retime your action shots.

![DJI Action 4 Resolution and FPS Screen](images/dji-action-4-resolution-fps-screen.jpg)

---

## 1. Frame Rate Selection Guide

| Frame Rate | Best Use Case | Timeline Playback (`25 fps` / `50 Hz`) |
| :--- | :--- | :--- |
| **25 fps** (or 24 fps) | Cinematic travel, sunrise, dialogue, bus window views | `1.0×` natural motion blur (`1/50 s` shutter) |
| **30 fps** | General vlog / US 60 Hz lighting | `1.0×` on 30 fps timelines |
| **50 fps** | Handheld walking, smooth `0.5×` slow-mo | `0.5×` clean half-speed without frame blending |
| **60 fps** | Action / sports on 30 fps timelines | `0.5×` smooth slow-mo |
| **100 fps / 120 fps** | High-speed stunts, pets (`Into_My_Cat`), water splashes | `0.25×` / `0.208×` ultra-smooth slow-mo |

## 2. Critical Mixed-FPS Rule in DaVinci Resolve
- **Project Timeline FPS Locks on First Import**: Set `timelineFrameRate` in Project Settings *before* importing media into an empty Media Pool.
- **Source Frame Math Matters**: When trimming via Scripting API (`AppendToTimeline`), `startFrame` and `endFrame` are in **source clip frames**:
  - `0:02`–`0:15` on a `23.976 fps` clip (`0038_D`) = frames `48` → `360` (`13.01s`).
  - `350` frames on a `100 fps` clip (`0039_D`) = `3.50s`.

## 3. Neural Engine Speed Warp in Resolve Studio 21
For ultra-smooth slow motion on 100/120 fps clips, `ResolveClient.apply_studio_speed_warp(item)` configures DaVinci Neural Engine **Speed Warp** using Resolve 21.2's integer enums:
```python
item.SetProperty("RetimeProcess", 3)     # Optical Flow
item.SetProperty("MotionEstimation", 4)  # Speed Warp
```

---

**Next**: [Phase 1.4 — Colour Profiles, CST, and Rec.709](Phase-1.4-Colour-Profiles-CST-and-Rec.709)
