---
title: Loading subtitles
description: Use a subtitle file beside the video, a track inside it, or a file on your server.
order: 10
---

## What it is for

Choose a track or subtitle file. Extract tracks for syncing, editing or translation.

![The Subtitles menu: Off, the video's own tracks with German playing and More (5), a French file under Beside the video, Load subtitle file…, then Timing, Second and Third subtitle, Search online… and Tools, numbered 1 to 5](../images/subtitles/load-menu.webp)

1. **Off**.
2. A track inside the video.
3. A file beside the video. Its format appears on the right, such as **SRT** or **ASS**.
4. **Load subtitle file…**.
5. **Tools**, where *Extract from this file* is.

## How to use it

1. Right-click the picture, open **Subtitles** and pick a track under
   **In this file** (past five, under **More**) or a file under **Beside the video**.
2. Click **Load subtitle file…** or name the file after the video, like *Film.ita.srt*.
   With *Film* and *Film 2* together, only *Film 2* lists *Film 2.ita.srt*.
   [Import several files](import.md).
3. Under **Tools** › **Extract from this file**, click each track you want. Kaveo queues them
   and lists each result under **Beside the video**. You can keep watching, even on a network share.

## Good to know

- **Off** clears paused local subtitles. Live streams may need playback to resume.
- Reading picture tracks requires OCR.
- Copies, translations too, say what they hold: *Italian — Forced*, *English — SDH*.
- A picked file is listed once; saved as a new copy, your file returns marked *original*.
- Under **Subtitle files on the server**, click a Jellyfin file to play it during extraction,
  or its bin to delete it. See [New files on a server](../sources/server-scan.md).
- A private title plays only the tracks inside its video.
- Broken accents (*Ã¨* for *è*): **Subtitles** › **Tools** › **Fix accented letters**.
