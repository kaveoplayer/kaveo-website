---
title: Resyncing a whole series
description: Re-time every subtitle of a film, a season or a series at once.
order: 32
---

## What it is for

Fix subtitles that drift or jump after a cut.

## How to use it

1. Open the **⋯** menu of a series, a season, a film or an episode and choose **Resync subtitles…**
   (on a season, **Resync this season's subtitles…**).
2. Check **Subtitles beside the video to check** for your file. For a series, expand **Reference:
   automatic for every episode** to see the files for each episode. Pick a reference track there
   or leave it on automatic. The reference supplies the timing.
3. Click **Resync**. Follow progress under **Activity** › **Translations**.

## Good to know

- **Automatic** uses a video track or, with a transcriber in **Settings › Subtitles**,
  the audio. It moves subtitles only for a confident match.
- If you change the text or delay during resync, Kaveo keeps your changes.
  Close the editor and retry.
- A reference you choose is the only one used, and its result is kept even when it fits poorly:
  the panel then warns you. Change it under the episode, at **Reference**, to resync it again.
- Kaveo corrects its own copy, never your files. Metered network folders wait.
- Grouped copies share corrected subtitles across servers and network folders. Choose one under
  **Beside the video**. Different cuts may need different timing.
- Each episode lists any placement or saving failures.
  Choose **Open episode** to [sync one by hand](sync.md).
- **Restore previous sync** undoes a correction. Edits made since are lost.
- A title only on a Jellyfin server cannot use its picture subtitles as a reference.
