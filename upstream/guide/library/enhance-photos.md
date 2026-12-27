---
title: Enhancing photos
description: Preview a larger photo and save a separate lossless copy.
order: 116
---

## What it is for

On Linux, double both dimensions without changing the original.

![The review window shows the photo, method and lossless output choice.](../images/library/enhance-photos-sheet.webp)

## How to use it

1. Open a photo and choose **Enhance…**. For up to 32 photos, right-click each thumbnail, choose **Select for enhancement**, then use the selection button.
2. Start with **Automatic** and **Smallest** to keep the smaller lossless copy per photo. Or choose a method and force **PNG** or **WebP**.
3. Click **Preview** to compare the first eligible photo, cropped for larger images. Check faces and lettering for invented details.
4. Check filenames and skipped items. Click **Add to queue** and close the window.
5. Follow progress in **Activity**. Choose **Retry** for interrupted jobs or **Show in folder** for finished copies.

## Good to know

- Use RGB PNGs or colour JPEGs (baseline or standard ten-scan progressive) without embedded metadata, transparency or companion files. Limits are 1920 pixels per side, 2,073,600 pixels total and 8 MiB. Allow 32 MiB per copy.
- Above 300 pixels per side or 76,800 pixels total, **Automatic** uses **Lanczos (CPU)** for the batch. For larger photos, try [installing](photo-models.md) **General 45% (GPU)**.
- Kaveo remembers choices even after cancellation. Queued jobs keep their settings and wait during playback.
