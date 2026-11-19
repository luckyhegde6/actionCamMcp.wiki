# DaVinci Resolve — Beginner Setup and Basics (Studio 21.2 on Windows 11)

> **Note:** This is the **initial setup and basics guide**. Advanced editing, Fusion effects, Fairlight audio production, detailed colour science and custom grading, custom LUT creation, advanced presets, and AI/MCP integration are **planned for later phases** and will be added in subsequent updates.

## System requirements covered in this guide

- **OS:** Windows 11
- **RAM:** 16 GB
- **GPU:** NVIDIA GTX 1650, 4 GB VRAM
- **Software:** DaVinci Resolve Studio 21.2

## 1. Installation and First Launch

### Installing DaVinci Resolve Studio 21.2

1. Download the installer from the [Blackmagic Design download page](https://www.blackmagicdesign.com/products/davinciresolve).
2. Run the installer as Administrator on Windows 11.
3. Follow the on-screen prompts, accepting the license agreement and choosing the default install location.
4. After installation, launch DaVinci Resolve Studio for the first time.

### First-launch preferences

On first launch, you may be prompted to configure:

- **Render and Media Storage Locations:** Set both to a fast internal drive (preferably an SSD). A dedicated folder such as `C:\DaVinciResolveProjects\Media` works well.
- **GPU Processing:** Ensure GPU processing is enabled. In Settings (cog icon, bottom right) → **Memory and GPU**, confirm "GPU Processing Mode" is set to **Automatic** or **CUDA**. With a GTX 1650, Resolve will use the integrated GPU plus the NVIDIA card.
- **OpenCL / CUDA:** For NVIDIA cards, CUDA is the default accelerator. Verify it is listed and active under GPU settings.

### Interface overview

DaVinci Resolve has six pages at the bottom of the workspace:

1. **Media** — Import and organize footage.
2. **Cut** — Quick rough-cut editing.
3. **Edit** — Traditional timeline editing with precise trims.
4. **Fusion** — Visual effects and compositing (*planned for a later guide*).
5. **Colour** — Colour correction and grading (*basic corrections covered here; advanced grading is planned for later*).
6. **Deliver** — Export and render final files.

## 2. Creating a Project and Setting Project Settings

### Create a new project

1. Launch DaVinci Resolve Studio.
2. In the **Project Manager** (shown on launch), click **New Project**.
3. Name it something like `Action4_Beginner_Project` and click **Add New**.
4. Click **Open Project** to enter the editing workspace.

### Set 1920×1080 and 25 fps BEFORE importing media

> **Critical step:** Always configure resolution and frame rate *before* importing footage so Resolve does not try to auto-match the project to your camera files.

1. Click the **cog icon** (Project Settings, bottom right).
2. Under **Master Settings**:
   - **Timeline resolution:** `1920×1080`
   - **Timeline frame rate:** `25` fps
   - **Project pixel aspect ratio:** `Square Pixels (1.0)`
3. Under **Capture and playback** (leave defaults for now).
4. Click **Save**.

## 3. Media Storage and Bins

### Understanding bins

Bins are folders inside the Media page that help you organize clips. Create bins at the top level for clarity:

1. In the **Media Pool** panel (bottom-left), right-click in the empty area.
2. Select **New Bin** and name them:
   - `01_Raw_Footage` — for imported Action 4 originals
   - `02_Media` — for music, sound effects, images
   - `03_Exports` — optional, for rendered intermediate files

You can create additional bins as needed (e.g., `B_Roll`, `Titles`, `Audio`).

## 4. Importing DJI Osmo Action 4 Originals

### Copying files from microSD

DaVinci Resolve does not have a direct camera-control or live-feed integration with the DJI Osmo Action 4. The standard workflow is:

1. Remove the microSD card from the Action 4.
2. Insert the card into your computer's card reader.
3. Navigate to the `DCIM` folder and locate the video files (typically named `A4_XXXX.MP4`).
4. **Copy the original files** from the microSD card to your project's media folder (e.g., `C:\DaVinciResolveProjects\Media\01_Raw_Footage`).
5. Verify that the copies are complete and playable before ejecting the card.

### Importing into Resolve

1. Go to the **Media** page.
2. In the **Media Pool**, right-click your bin (`01_Raw_Footage`).
3. Select **Import Files** (or drag and drop files from File Explorer into the Media Pool).
4. Navigate to your copied files and select them.
5. The clips will appear in the Media Pool ready for use.

## 5. Working Across the Media / Edit / Deliver Pages

### Media page (organization)

- Browse imported clips in the **Media Storage** panel (left).
- Preview clips by double-clicking.
- Use the **Metadata** panel to add notes to clips if desired.

### Edit page (timeline assembly)

1. Click the **Edit** tab at the bottom to switch pages.
2. Drag clips from the Media Pool onto the timeline (the large area at the bottom).
3. Clips will appear in the order you drag them.

### Deliver page (export)

- Covered in section 7 below.

## 6. Timeline Assembly, Trimming, and Straight Cuts

### Adding clips to the timeline

- Drag a clip from the Media Pool onto the timeline.
- Clips snap together by default (ripple mode is enabled).

### Straight cuts

- The simplest edit: place two clips next to each other on the timeline with no transition.
- To trim: hover over the edge of a clip on the timeline until the cursor changes to a trim icon, then drag the edge to adjust the cut point.

### Basic trimming techniques

| Tool / Action | How to use |
|---|---|
| Blade tool (B key) | Press **B**, then click on the timeline to cut a clip into two pieces. Press **V** (arrow tool) to go back. |
| Trim edge drag | Hover over the clip edge, drag left or right to shorten/extend. |
| Ripple delete | Right-click a clip or gap → **Delete** (ripple) to remove and close the gap. |

### Assembly workflow for a simple sequence

1. Place your first clip (Establishing shot) at the start of the timeline.
2. Add subsequent clips (Detail, Movement, Action, Point of view, Closing) in order.
3. Trim the start and end of each clip so transitions are clean.
4. Use straight cuts between shots (no effects needed for a basic edit).
5. Preview the full sequence by pressing **Spacebar**.

## 7. Adding Simple Titles

1. In the Edit page, go to the **Title+** tab (top-left of the viewer, next to the clip name).
2. Choose a preset title style or create a new one.
3. Double-click the title clip on the timeline to open the Inspector panel.
4. Edit the text content in the **Text** tab of the Inspector.
5. Adjust position, size, and font as needed.
6. Drag the title clip to the desired position on a separate video track above your footage.

## 8. Basic Audio Levels

### Setting audio levels

1. In the Edit page, expand the audio tracks in the timeline by clicking the **track controls** (wrench icon or track headers).
2. Select a clip and open the **Inspector** (top-right).
3. Under **Audio** → **Volume**, adjust the level. A good starting point for dialogue or natural sound is around **0 dB** to **−6 dB**.
4. Use the **audio meters** (right side of the viewer) to monitor levels while playing — aim for peaks around **−12 dB** to **−6 dB**, avoiding red (0 dB clipping).

### Basic audio cleanup tips

- Lower background noise by reducing overall volume rather than boosting.
- If you add background music, set the music level significantly lower (around **−18 dB** to **−24 dB**) so it does not overpower the main audio.
- Enable **Audio Enhancements** (in the Inspector) for basic noise reduction if available in your Resolve version.

## 9. Basic Colour Correction Only

> This section covers **basic colour correction only**. Advanced colour grading, node-based grading, custom LUT creation, and deep colour-science exploration are planned for later guides.

### Applying the LUT

DaVinci Resolve uses LUTs (Look-Up Tables) for colour conversion.

### Installing and selecting LUTs

1. **Locate your LUT folder:** The default LUT location is:
   - Windows: `C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\LUTs\Rec709`
2. **Add LUTs:** Place your `.cube` LUT files into this folder. Resolve may require a restart or a LUT folder refresh (right-click in the LUT selector → **Refresh LUTs**).
3. **Using the D-Log M LUT:** DJI cameras recorded in D-Log M colour mode have a flat, low-contrast log profile. To convert this footage to a viewable Rec.709 image:
   - Select the clip in the timeline.
   - Go to the **Colour** page.
   - In the Inspector panel (top-right), under the **Image Processing** tab, find the **LUT** dropdown.
   - Select the DJI D-Log M → Rec.709 conversion LUT.
   - The clip should now display normal contrast and saturation.

### Critical: Only apply D-Log M LUT to D-Log M footage

- If your Action 4 footage was recorded in **Normal** colour mode (which is the default and recommended for beginners), **DO NOT apply the D-Log M LUT**. Normal footage already uses a Rec.709 colour curve, and applying the D-Log M LUT will make the image look washed out and incorrect.
- Check your camera's colour mode before importing. Only apply the D-Log M → Rec.709 conversion LUT to footage confirmed to have been recorded in **D-Log M** mode.

### Basic correction steps (in the Colour page)

1. **Lift wheel:** Adjust shadows. If your shadows look too dark, nudge the lift wheel slightly to the right.
2. **Gamma wheel:** Adjust mid-tones. Use this to fine-tune the overall brightness.
3. **Gain wheel:** Adjust highlights. If the sky or bright areas are blown out, nudge the gain wheel to the left.
4. Use the **scopes** (Waveform and Vectorscope) to check exposure accuracy.
5. Keep corrections subtle — small adjustments produce the most natural results.

## 10. Exporting — Render H.264 MP4 1080p25 for YouTube

### Export settings for YouTube

1. Switch to the **Deliver** page.
2. Under **Export Settings** (right side):
   - **File format:** MP4
   - **Video Codec:** H.264
   - **Resolution:** 1920×1080
   - **Frame rate:** Same as project (25 fps)
   - **Quality:** CBR or VBR, 2-pass. Set bitrate to **15–20 Mbps** for good quality at 1080p.
   - **Audio Codec:** AAC
   - **Audio Sample Rate:** 48000 Hz (default)
   - **Audio Bitrate:** 320 kbps (maximum for AAC)
3. Click **Add to Render Queue**.
4. In the **Render Settings** at the bottom, confirm the output file name and location.
5. Click **Render All**.

### YouTube upload tips

- H.264 MP4 is the recommended format for YouTube uploads.
- 1080p at 25 fps with ~15–20 Mbps bitrate produces a clean upload suitable for YouTube.
- After rendering, upload the file through YouTube Studio.

## 11. Beginner Project and Export Presets

Save your preferred settings as presets for reuse across projects.

### Suggested preset names

| Preset Type | Suggested Name | Use Case |
|---|---|---|
| Project Preset | `1080p25_Basic_Project` | Default project: 1920×1080, 25 fps, H.264-ready |
| Export Preset | `YouTube_1080p25_H264` | H.264 MP4, 1080p, 25 fps, 15–20 Mbps |
| Export Preset | `YouTube_1080p30_H264` | H.264 MP4, 1080p, 30 fps (if needed for specific content) |
| LUT Preset | `DJI_DLogM_to_Rec709` | Applied in Colour page for D-Log M footage only |

### Saving a project preset

1. Go to **Project Settings** (cog icon).
2. At the bottom, click **Save As Preset** to save your current project configuration for reuse.

### Saving an export preset

1. Go to the **Deliver** page.
2. Configure all your export settings.
3. At the bottom, click **Save as Preset** and give it a name (e.g., `YouTube_1080p25_H264`).
4. Next time, select the preset from the Preset dropdown to reload your settings.

## Summary Checklist

- [ ] Install DaVinci Resolve Studio 21.2 and configure GPU processing
- [ ] Set project to 1920×1080 and 25 fps before importing
- [ ] Create bins for organized media management
- [ ] Copy Action 4 original files from microSD to project media folder (no direct camera control)
- [ ] Import files into Resolve Media Pool
- [ ] Assemble timeline with straight cuts between shots
- [ ] Add simple titles using the Title+ tool
- [ ] Set basic audio levels (peak ~−12 to −6 dB, music ~−18 to −24 dB)
- [ ] Apply D-Log M → Rec.709 LUT **only** to D-Log M footage (not Normal footage)
- [ ] Perform basic colour correction (Lift/Gamma/Gain)
- [ ] Export H.264 MP4 1080p25 for YouTube
- [ ] Save project and export presets for reuse