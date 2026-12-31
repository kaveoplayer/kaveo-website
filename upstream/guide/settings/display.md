---
title: Display & HDR
description: Match the picture to the screen it is shown on, one display at a time.
order: 100
---

## What it is for

**Settings › Display & HDR** decides what your screen is sent and how HDR is fitted to it.

![Settings, Display & HDR selected in the rail with its HDR output, Tone mapping and Format & refresh sub-items. Beside it the Output group — HDR output on Auto — HDR if supported, Use HDR on SDR content off, Display peak on Auto with a note that both apply live, then Disc subtitle brightness in HDR on As on the disc — and Signal & calibration with Mastering peak, Mastering black and Calibration LUT. The three tabs and the Per-display settings group are above the picture.](../images/settings/display.webp)

## How to use it

1. **Editing settings of** picks the screen. Your choice stays selected when you move the window. **Create a profile for this display**, **Copy values from** and **Delete profile** manage them.
2. **HDR output** holds **Output**: **HDR output**, **Use HDR on SDR content** — off: only an HDR
   film switches the screen ([HDR output](../watching/hdr.md)) — **Display peak** and **Disc
   subtitle brightness in HDR**; then
   **Signal & calibration**: **Mastering peak**, **Mastering black** and **Calibration LUT** (grading is
   [Picture](picture.md)). **Override** in a value's menu sets your own.
3. **Tone mapping** holds **SDR tone-map target**, **Display black** (in SDR and HDR; 0 suits an OLED), **Tone-map curve**,
   **Gamut mapping**, **HDR metadata**, **Contrast recovery**, **Mastering clip**, **Film response**
   and **Inverse tone mapping**, then
   **Dynamic tone-mapping (peak detection)**: **Peak detection**, **Peak percentile**, **Smoothing
   period**, **Scene-change threshold (low)** and **Scene-change threshold (high)**.
4. **Format & refresh** holds **Output (bit depth & gamut)**: **Display bit depth** (on
   **Auto**, 12 needs KDE's "Prefer color accuracy", a few watts, and a connection that carries
   more than 10 bits — the note says when it does not; on Windows **Auto** follows the bit depth set in
   the graphics driver's control panel; 12, and HDR shown on the scRGB surface, skip costly **Error diffusion**), **Output range**, **Output gamut**, **Picture gamma**; **Display refresh**: **Match
   refresh to content**, **Refresh policy**; **Presentation**: **Lighter presentation**, **Full brightness during playback**.

## Good to know

- **SDR tone-map target** sets the screen brightness Kaveo assumes when converting HDR to SDR.
  Leave it on **Auto** unless you know the screen’s peak in SDR. Entering its higher HDR peak
  can darken midtones.
- A screen with no profile uses **Global (displays without a profile)**; a saved one follows the
  player to its screen, and an unidentified screen gets none.
- **Disc subtitle brightness in HDR** is for disc subtitles.
- **Output gamut** on **Auto** follows your desktop in HDR. With KDE's "Wide Color Gamut" on, it
  sends BT.2020 and your screen fits the colours itself; with it off, it fits the picture into the
  colours your screen reports, so a colour beyond them keeps its hue instead of being cut off. A
  system that describes no colours gets BT.2020. While an HDR film plays, a note under the row says
  which. **BT.2020** sends the picture unchanged: with "Wide Color Gamut" off, vivid shades merge
  and some colours change tint.
- A forced **Output gamut** limits HDR colours. When paused, wait for the picture to refresh.
  For SDR, match the screen calibration. The row tells you when desktop colour management
  overrides this choice. Most P3 screens use **P3 (D65)**.
- On KDE, **Match refresh to content** distinguishes 23.976 Hz from 24 Hz
  when your screen offers both at the current resolution.
- On KDE, **Full brightness during playback** helps when a film looks dark because the desktop
  dimmed the screen: each film then starts at full brightness, in a window or fullscreen.
- Nothing is kept until **Save** ([Saving changes](saving.md)), which also switches HDR on or off.
