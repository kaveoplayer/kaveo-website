---
title: Rendering
description: Who decodes the video, and how finished frames reach the screen.
order: 110
---

## What it is for

**Settings › Rendering** is the machinery under a film rather than its look: which decoder opens it,
and how finished frames reach the screen.

![Rendering settings with a note about reloading the video. Under Decode, Decoder is set to Hardware (NVDEC/…), with Strict decoding and Zero-copy decode off. Presentation shows Frame mixer on Oversample (smooth) and Vertical sync on Auto. Queues shows 8 frames each for Decode prefetch depth and Present lookahead, 0 for Upscaler ring and 1 for Frames in flight.](../images/settings/rendering.webp)

## How to use it

1. Under **Decode**, leave **Decoder** on **Hardware (NVDEC/…)**. Kaveo falls back to **Software**
   if hardware decoding is unavailable. Choose **Software** to use the processor from the start.
2. Turn on **Strict decoding** to stop at the first decoding error. With it off, Kaveo can skip damaged sections.
3. **Zero-copy decode** saves a little bandwidth and starts off.
4. Under **Presentation**, **Frame mixer** starts on **Oversample (smooth)**; **Nearest (no blend)**
   invents no frames, and every other entry blends them — frame interpolation.
5. Leave **Vertical sync** on **Auto** unless you see tearing or stutter. **Queues** controls
   how many frames Kaveo prepares in advance.

## Good to know

- **Zero-copy decode** is switched off for you while the neural upscaler runs,
  and the switch still shows whatever you set.
- Changing any setting under **Decode** or **Queues**, or changing **Frame mixer** or
  **Vertical sync**, briefly reloads the film where you were. Click **Save** to keep the change
  without repeating the preview. See [Saving changes](saving.md).
- On Windows, **Exclusive fullscreen** (experimental) applies when you open a supported film.
