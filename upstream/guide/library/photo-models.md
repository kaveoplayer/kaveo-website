---
title: Installing photo models
description: Add a trusted model for photo previews and copies.
order: 118
---

## What it is for

On Linux with a compatible NVIDIA GPU, add a model for [enhancing photos](enhance-photos.md).

![The installer asks for a local ONNX file and an independent checksum.](../images/library/photo-models-installer.webp)

## How to use it

1. Open a local photo and choose **Enhance…**, then **Install a model…**.
2. Use **Choose file…** or enter the full path to a trusted ONNX file.
3. For a custom model, paste the SHA-256 supplied separately by the author. Kaveo already knows the checksums for its General and x2plus versions.
4. Choose **Verify and install** and wait for confirmation.
5. Restart Kaveo, select the method and try **Preview** before saving copies.

## Good to know

- Install only models you trust. A matching checksum confirms the file’s identity but cannot guarantee safety or compatibility.
- Custom models must be self-contained, up to 128 MiB, with one dynamic RGB float32 input in sRGB and one RGB output at 2× or 4×.
- A new custom model takes over after restart. Finish pending copies first. Kaveo never selects a custom model automatically.
