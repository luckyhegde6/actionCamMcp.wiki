# Phase 1.4 — Colour Profiles, CST, and Rec.709

Understanding **Normal**, **10-bit D-Log M**, **HLG**, **Color Space Transform (CST)**, and **Rec.709** keeps your Action 4 footage vibrant without crushed shadows or washed-out skin tones.

![DJI Action 4 Colour & Camera Features](images/dji-camera-feature.jpg)

---

## 1. Action 4 Colour Profiles Compared

| Profile | Bit Depth | When to Use | LUT / CST Required? |
| :--- | :--- | :--- | :--- |
| **Normal** | 8-bit / 10-bit | Fast turnaround, beginner edits | **No** (already Rec.709) |
| **D-Log M** | 10-bit | High-contrast sunrise, travel, grading flexibility | **Yes** (`DJI OSMO Action 4 D-Log M to Rec.709 V1.cube` or CST) |
| **HLG** | 10-bit HDR | HDR TV/YouTube delivery pipelines | **Yes** (Rec.2100 HLG → Rec.709 CST for SDR) |

> **Rule**: Never apply a D-Log M conversion LUT onto footage shot in **Normal** colour — it will over-saturate and clip contrast.

## 2. Official DJI LUT vs CST Pipeline in DaVinci Resolve
1. **Base Technical Conversion (Node 1)**:
   In Resolve's Scripting API, `SetLUT()` requires paths relative to `Support/LUT/`:
   ```python
   item.SetLUT(1, "DJI/DJI OSMO Action 4 D-Log M to Rec.709 V1.cube")
   ```
2. **Fine-Tuning Exposure & Warmth (`SetCDL`)**:
   Instead of stacking a second creative LUT, shape brightness and warmth with `SetCDL()` (`ResolveClient.apply_color_grade()`):
   - **Sunrise / Travel (`Journey_Edit`)**: `Slope="1.08 1.07 1.04"`, `Offset="0.025 0.025 0.022"`, `Power="0.97 0.98 1.00"`, `Saturation="1.10"`.
   - **Vibrant Pet Showcase (`Into_My_Cat`)**: `Slope="1.03 1.02 1.00"`, `Offset="0.01 0.01 0.01"`, `Saturation="1.14"`.
3. **CST Alternative**:
   Use a **Color Space Transform** OFX node (`Input: Rec.709 / D-Log M` or `DaVinci Wide Gamut` intermediate → `Output: Rec.709 / Gamma 2.4`) when mixing multiple camera brands.

![DJI Camera Feature Detail](images/dji-camera-feature-detail.jpg)

---

**Next**: [Phase 1.5 — Media Workflow and Resolve Performance](Phase-1.5-Media-Workflow-and-Resolve-Performance)
