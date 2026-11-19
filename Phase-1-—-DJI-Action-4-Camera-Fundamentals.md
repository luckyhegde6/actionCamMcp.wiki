# Phase 1 — DJI Action 4 Camera Fundamentals

Welcome to Phase 1 of the IlluMen_Dev Video Production Lab. This phase teaches reliable camera setup, safe recording, handheld shooting, and a first short video before moving into advanced exposure, colour grading, LUTs, or AI editing.

## Your equipment and starting point

| Item | Your setup |
| --- | --- |
| Camera | DJI Osmo Action 4, firmware updated |
| Card | SanDisk Extreme 128 GB, V30 |
| Mount | Handheld |
| Audio | Built-in camera microphones |
| Computer | Windows 11, 16 GB RAM, NVIDIA GTX 1650 4 GB |
| Editor | DaVinci Resolve Studio 21.2 |
| Preferred output | 1080p |
| Region | India — 50 Hz mains lighting |

## 1. Beginner camera configuration

![DJI Action 4 Product](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/dji-action-4-product.jpg)
*Illustrative reference photo. Camera UI screenshots may vary by firmware; do not present as official DJI.*

Start with this everyday profile for mixed indoor/outdoor handheld recording:

| Setting | Starting value |
| --- | --- |
| Mode | Video |
| Aspect ratio | 16:9 |
| Resolution | 1080p |
| Frame rate | 25 fps |
| Exposure | Auto |
| EV compensation | 0 |
| White balance | Auto |
| Colour | Normal |
| Stabilization | RockSteady 3.0 |
| Field of view | A natural/less distorted option such as Standard or Dewarp, when available |
| Audio | Built-in microphones |

Controls vary with firmware and recording mode. If a control is unavailable in the selected mode, use the current on-camera options and consult the official DJI manual rather than assuming a menu path.

### Why 25 fps?

India commonly uses 50 Hz mains power. 25 fps is a practical starting frame rate for indoor lighting and natural-looking everyday motion. It does not guarantee that every LED or dimmer will be flicker-free. Test the actual location. Later, when you understand exposure, compare a shutter near 1/50 second for 25 fps.

## 2. Colour profile — Normal vs D-Log M

![DJI Action 4 Resolution and FPS Screen](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/dji-action-4-resolution-fps-screen.jpg)
*Illustrative reference — camera UI screenshots may vary by firmware; do not present as official DJI.*

![DJI Action 4 PRO Mode Screen](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/dji-action-4-pro-mode-screen.jpg)
*Illustrative reference — camera UI screenshots may vary by firmware; do not present as official DJI.*

* **Normal:** ready-to-view colour and contrast; best for learning and simple editing.
* **D-Log M:** a flatter 10-bit capture profile intended for post-production colour management.
* Start with Normal. Do not apply a D-Log M-to-Rec.709 conversion LUT to Normal footage. They are different capture profiles.

We will move to D-Log M only after you understand exposure, white balance, scopes, colour spaces, and CST workflows.

## 3. Stabilization

![DJI Action 4 Exposure and White Balance Screen](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/dji-action-4-exposure-wb-screen.jpg)
*Illustrative reference — camera UI screenshots may vary by firmware; do not present as official DJI.*

![DJI Camera Feature](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/dji-camera-feature.jpg)
*Illustrative reference photo. Camera UI screenshots may vary by firmware; do not present as official DJI.*

![DJI Camera Feature Detail](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/dji-camera-feature-detail.jpg)
*Illustrative reference photo. Camera UI screenshots may vary by firmware; do not present as official DJI.*

* **RockSteady 3.0:** use as the everyday handheld baseline.
* **RockSteady 3.0+:** compare when you need stronger stabilization; check the additional crop and detail.
* **HorizonBalancing / HorizonSteady:** use when a level horizon is more important than maximum framing flexibility. Availability depends on resolution and frame rate; stronger horizon correction can crop the image.

Stabilization cannot fix abrupt wrist turns or careless walking. Your body technique still matters.

## 4. Handheld shooting technique

1. Hold the camera securely with both hands when practical.
2. Keep elbows close to your body.
3. Use short, soft steps when walking.
4. Move your body slowly instead of flicking your wrists.
5. Record a short static hold before and after each movement.
6. Keep the horizon level and the lens clean.

## 5. Indoor and outdoor shooting

| Environment | Beginner approach |
| --- | --- |
| Bright daylight | Auto exposure; watch bright skies and highlights |
| Garden / nature | RockSteady; hold static detail shots |
| Indoor LED lighting | 25 fps starting point; test for flicker |
| Evening | Add light if possible; avoid fast movement |
| Night | Keep the camera stable and avoid underexposure |
| Talking to camera | Keep the camera close enough for clear speech |

## 6. Built-in microphone audio

* Keep the camera close enough to the speaker.
* Do not cover the microphone openings with fingers or accessories.
* In wind, turn away from the airflow and test wind-noise reduction.
* Record 10 seconds of room tone and outdoor ambience.
* Listen with headphones before an important shoot.

## 7. SanDisk Extreme 128 GB V30 card workflow

Your V30 speed class is a sensible starting point, but the exact SanDisk Extreme 128 GB SKU is not confirmed as a DJI-listed model solely from the V30 marking. Check the U3 mark and exact model number against DJI's current recommended list.

1. Back up any existing footage.
2. Insert the card and confirm the camera recognizes it.
3. Format in-camera only after backup.
4. Record a 10-minute continuous test at your intended settings.
5. Play it on the camera.
6. Copy it to Windows and play the copied file from beginning to end.
7. For important shoots, make a second backup before reusing the card.

A V30 marking does not prove card authenticity or health. If recording errors occur, stop relying on the card until tested.

## 8. First practical exercise — Your first mini-film

Create a 30–60 second video called **A Day Through My Lens**. Capture each shot for about 8–12 seconds, then trim it during editing.

### Shot 1 — Establishing

![Shot 01 — Establishing](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/shot-01-establishing.jpg)
*Illustrative reference photo. Camera UI screenshots may vary by firmware; do not present as official DJI.*

Record a wide, static view that tells the viewer where the scene takes place. Keep the horizon level.

### Shot 2 — Detail

![Shot 02 — Detail](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/shot-02-detail.jpg)
*Illustrative reference photo. Camera UI screenshots may vary by firmware; do not present as official DJI.*

Record a plant, object, tool, or texture. The Action 4 has a minimum focus distance; keep the subject far enough away for it to remain sharp (approximately 0.4 m).

### Shot 3 — Movement

![Shot 03 — Walking Movement](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/shot-03-walking-movement.jpg)
*Illustrative reference photo. Camera UI screenshots may vary by firmware; do not present as official DJI.*

Make one slow pan or deliberate camera move. Take several seconds, and avoid quick wrist turns.

### Shot 4 — Action

![Shot 04 — Electronics Activity](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/shot-04-electronics-activity.jpg)
*Illustrative reference photo. Camera UI screenshots may vary by firmware; do not present as official DJI.*

Show an activity: hands working on a computer, assembling something, preparing food, or another simple task.

### Shot 5 — Point of view

![Shot 05 — POV Trail](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/shot-05-pov-trail.jpg)
*Illustrative reference photo. Camera UI screenshots may vary by firmware; do not present as official DJI.*

Show what you see from a natural eye-level or chest-level perspective. Keep the camera movement controlled.

### Shot 6 — Closing

![Shot 06 — Closing Sunset](https://raw.githubusercontent.com/luckyhegde6/actionCamMcp/docs/phase-1-visual-learning-wiki/docs/assets/shot-06-closing-sunset.jpg)
*Illustrative reference photo. Camera UI screenshots may vary by firmware; do not present as official DJI.*

Finish with a calm wide shot or meaningful detail. Hold it still for a few seconds.

### Audio practice

Record a short introduction, 10 seconds of indoor ambience, and 10 seconds of outdoor ambience. Listen back and note wind, fan, traffic, handling noise, and speech clarity.

## 9. Copy footage and make your first Resolve project

1. Copy camera originals to a clearly named Windows project folder; do not edit from the only copy on the card.
2. Create a Resolve project named `Action4_Learning_01`.
3. Before importing footage, set the timeline to 1920 × 1080 and 25 fps.
4. Import and organize the six selected clips.
5. Trim camera handling at the start and end.
6. Use straight cuts and natural sound; avoid complex effects and creative LUTs.
7. Export an H.264 MP4 at 1080p/25 fps, then watch the rendered file from beginning to end.

For your GTX 1650 4 GB and 16 GB RAM, use Timeline Proxy Resolution at Half or Quarter if playback stutters. Generate proxy media for difficult-to-decode footage. Avoid heavy temporal noise reduction and complex Fusion effects in this first exercise.

## 10. Phase 1 completion checklist

* [ ] Confirm card markings and run a test recording.
* [ ] Configure 1080p / 25 fps / Normal / RockSteady.
* [ ] Record all six shot types.
* [ ] Capture speech and ambience samples.
* [ ] Copy and verify original footage on Windows.
* [ ] Build a 30–60 second Resolve timeline.
* [ ] Export and review the final video.

## Next lessons

1. **Phase 1.2 — Exposure:** shutter speed, ISO, EV compensation, white balance, clipping, and exposure review.
2. **Phase 1.3 — Frame rates:** 25/30/50/60 fps and slow motion.
3. **Phase 1.4 — Colour profiles:** Normal, D-Log M, HLG, CST, and Rec.709.
4. **Phase 1.5 — Media workflow:** metadata, previews, proxies, clipping checks, and Resolve performance.

## Official references

* [DJI Osmo Action 4 specifications and recommended microSD cards](https://www.dji.com/osmo-action-4/specs)
* [DJI Osmo Action 4 support](https://www.dji.com/support/product/osmo-action-4)
* [Blackmagic Design DaVinci Resolve training](https://www.blackmagicdesign.com/products/davinciresolve/training)