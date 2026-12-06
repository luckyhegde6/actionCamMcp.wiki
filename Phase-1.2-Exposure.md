# Phase 1.2 — Exposure

Mastering exposure on the **DJI Osmo Action 4** prevents blown-out sunrise highlights and noisy night shadows before your footage ever reaches DaVinci Resolve.

![DJI Action 4 Exposure and White Balance Controls](images/dji-action-4-exposure-wb-screen.jpg)

---

## 1. Shutter Speed & the 180° Rule
- Match shutter speed to roughly **2× your frame rate**:
  - **25 fps** → `1/50 s` (ideal for 50 Hz mains lighting in India to prevent LED/streetlamp flicker)
  - **50 fps** → `1/100 s`
  - **100 fps** → `1/200 s`
- In bright daylight, use an **ND filter** (ND8 / ND16 / ND32) rather than pushing shutter speed to `1/2000 s` if you want natural motion blur.

## 2. ISO & Dynamic Range
- Keep ISO as low as practical (**ISO 100–400** in daylight, **ISO 800–1600** max at dusk/night).
- Lock a reasonable **Max ISO** ceiling in Pro Mode so auto-exposure doesn't spike grain mid-pan.

## 3. EV Compensation & Clipping
- Dial **EV `-0.3` to `-0.7`** during bright sunrise or sky/water scenes to protect highlight detail (clouds, sun reflections).
- Enable **Overexposure Warning (Zebras)** on the Action 4 screen: clipped white pixels cannot be recovered in post.

## 4. White Balance (WB)
- **Never leave WB on Auto** for multi-clip sequences — shifting color temperature between cuts breaks continuity.
- Lock manual Kelvin values:
  - **Sunrise / Golden Hour**: `4500K – 5200K` (preserves warm amber tones)
  - **Midday Daylight**: `5500K – 5600K`
  - **Overcast / Shade**: `6000K – 6500K`

## 5. Exposure Review in DaVinci Resolve
- Open the **Color** page **Scopes (`Ctrl+Shift+W`)** and inspect the **Waveform**:
  - Keep highlights below `1023` (10-bit) / `100 IRE` and shadows above `0` unless intentionally crushed.
  - Use `SetCDL()` (`Offset` / `Slope` / `Power`) to gently lift midtones without clipping skies.

![DJI Action 4 Pro Mode Screen](images/dji-action-4-pro-mode-screen.jpg)

---

**Next**: [Phase 1.3 — Frame Rates and Slow Motion](Phase-1.3-Frame-Rates-and-Slow-Motion)
