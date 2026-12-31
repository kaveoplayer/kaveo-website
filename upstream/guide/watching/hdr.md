---
title: HDR output
description: Send HDR video to an HDR display.
order: 60
---

## What it is for

An HDR film carries brighter highlights and richer colour than an ordinary video. Kaveo can send it to
an HDR-capable display so it looks the way it was mastered.

![Settings › Display & HDR on its HDR output tab while an SDR film is open: Per-display settings on the global profile, then HDR output on Auto — HDR if supported, Use HDR on SDR content off with a notice explaining why HDR output stays off for this SDR title, and Display peak on Auto — from the display](../images/watching/hdr-settings.webp)

## How to use it

1. While a video plays, press **Ctrl+H** and pick the **Display & HDR** tab, or open
   **Settings › Display & HDR**.
2. Set **HDR output** to **Auto — HDR if supported** (the default), then click
   **Save**. If Kaveo misses your screen's HDR, pick
   **On — Force HDR output** (Linux); Windows'
   **On — strict HDR passthrough** sends the film uncompressed.
3. On Windows, run Windows HDR Calibration first. **Auto** accepts a reported peak
   from 100 to 2000 nits and assumes 600 if the value is missing or outside that range.
4. For an incorrect reading, set **Display peak** to **Override** and enter the rated HDR peak.
   A Wayland compositor's target takes precedence. Strict passthrough ignores this setting.

## Good to know

- HDR engages only while an HDR video plays; Kaveo restores your display when it closes.
- An SDR film never switches the display, unless you turn on **Use HDR on SDR content** (off by default).
- Music never switches the display: there is no picture to show in HDR.
- Dolby Vision and HLG: see [Dolby Vision](dolby-vision.md) and [HLG video](hlg.md).
- On Linux, KDE Plasma switches the display and shows HDR in the window by itself. On other desktops
  the window stays SDR: their compositor cannot yet be told that the picture is HDR.
