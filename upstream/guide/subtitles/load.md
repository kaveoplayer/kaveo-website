---
title: Loading subtitles
description: Use a subtitle file beside the video, a track inside it, or a file on your server.
order: 10
---

## What it is for

Play a subtitle file beside the video, a track inside it, or a file on your Jellyfin server. A file you
pick, or a track you extract, becomes your copy to sync, edit or translate.

![The Subtitles menu: Off, the video's own tracks with German playing and More (5), a French file under Beside the video, Load subtitle file…, then Timing, Second and Third subtitle, Search online… and Tools, numbered 1 to 5](../images/subtitles/load-menu.webp)

1. **Off**.
2. A track inside the video.
3. A subtitle file beside it.
4. **Load subtitle file…**.
5. **Tools**, where *Extract from this file* is.

## How to use it

1. Right-click the picture, open **Subtitles** and pick a track under
   **In this file** (past five, under **More**) or a file under **Beside the video**.
2. To add a file, click **Load subtitle file…**, or save one beside the video named like it:
   *Film (2016).ita.srt*. Many at once: [Importing](import.md).
3. To extract a track, open **Tools** › **Extract from this file** and click it. Kaveo reads the
   video (network: after playback), then lists it under **Beside the video**.

## Good to know

- A picture-based track, as on most Blu-rays, cannot be extracted: its row is greyed.
- Copies, translations too, say what they hold: *Italian — Forced*, *English — SDH*.
- On a Jellyfin title, the server's files are under **Subtitle files on the server**: click one to play
  it (later episodes follow its language), or its bin to delete it. Copied one there:
  [New files on a server](../sources/server-scan.md).
- A private title plays only the tracks inside its video.
- If a file shows broken accents (*Ã¨* for *è*), **Subtitles** › **Tools** offers
  **Fix accented letters**; **Undo the accent fix** reverts it.
