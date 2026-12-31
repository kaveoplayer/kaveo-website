---
title: Upscaler
description: The picture pipeline — what is done to a frame, in the order it happens.
order: 90
---

## What it is for

**Settings › Upscaler** controls how Kaveo repairs, enlarges, shrinks and finishes each frame.

![Settings, Upscaler selected in the rail with its Source, Upscaling, Downscaling, Output and Advanced sub-items. Beside it the caption How the picture is rebuilt at a higher resolution, the five tabs with Upscaling chosen, a Status row reading Passthrough — the neural upscaler is not running, then Picture enlargement with Stop using the net at and Luma upscale, Colour (chroma) with Chroma upscale, the two closed folds Filter shape — luma (advanced) and Filter shape — chroma (advanced), Sigmoidal upscaling on, and Neural strength with Strength at 1.00 and a note pointing to Neural model under Luma upscale. The Edge halo limiter heading closes the picture; the tab carries on below it, Render scale with it.](../images/settings/upscaler.webp)

## How to use it

1. Check **Status**. With the neural upscaler off, it reads *Passthrough — the neural upscaler is not running*.
2. On **Upscaling**, choose **Picture enlargement** › **Luma upscale** › **Neural model**.
   **Content type** selects the model family. **Stop using the net at** skips large sources.
3. Adjust **Chroma upscale**, **Sigmoidal upscaling**, **Strength**, **Limit edge halos** and **Render scale**.
4. **Source** offers **Reduce banding**, **Sharpness**, **CAS** and **Line darkening**.
   **Downscaling** shrinks oversized frames. **Output** controls **Anti-ringing**,
   **Deinterlacing**, **Output dithering** and **Error diffusion**.
5. Choose **Advanced** › **Engine** › **Execution provider**, then [**Save**](saving.md).

## Good to know

- **Error diffusion** is off at 12 bits and on scRGB. If its playback note reports
  insufficient shared memory, shrink the window or choose another method.
  Resizing preserves your selection.
- On **Advanced**, **Base model** › **Default location** looks for *anime_upscaler.onnx*
  in the *models* folder beside Kaveo. If missing, use **Browse…** to select an ONNX file.
  **Anime model** and **Live-action model** can override it.
- **Strength** and **Limit edge halos** stay editable when the neural upscaler is off.
  Their notes point to **Luma upscale**.
- Only **TensorRT-RTX (NVIDIA)** uses **CUDA Graphs**, including when **Auto** selects it.
  Other providers keep the preference inactive.
- The first play after a model or provider change is slower — **Status** reads
  *Optimizing for your GPU…*.
- [Picture](picture.md) covers colour and placement; [Rendering](rendering.md) the decoder and frame
  delivery.
