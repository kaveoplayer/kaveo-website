---
title: Extracting subtitles
description: Write the subtitle tracks inside a film's, an episode's or a whole series' videos out as subtitle files.
order: 17
---

## What it is for

Take the subtitles out of a title's or collection's videos.
Each track becomes its own file, in its own format, named after its video: *Episode.it.ass*.

![The Extract subtitles dialog for Sintel: one Italian SRT written, nine other tracks left out; below, the languages, where to save, and the options](../images/subtitles/extract-dialog.webp)

## How to use it

1. Open a title's **⋯** menu, or right-click a collection, and choose **Extract subtitles…**.
2. Rows say what is written and skipped; **Add videos…** and **Add folder…** add more.
3. Under **Languages**, tick the languages you want, or choose **All languages**.
4. Click **Extract**. **Stop** ends the run.
5. **Show in folder** opens where they went.

## Good to know

- Languages start from **Settings › Subtitles**.
- An existing file is never replaced: the new one is *Episode.2.it.ass*.
- Picture subtitles (PGS, VobSub): **Keep original** copies them, **Read as text (OCR)** makes an
  SRT, slowly, with Tesseract (**Settings › Components**).
- **Also extract attached fonts** puts a styled subtitle's fonts beside it.
- **Onto the title** adds each subtitle to its title, listed in the player; nothing is written
  beside the video. A network folder's video starts there.
- Into a [network folder](../sources/network-folders.md), each video's files go when done.
  **Stop** sends nothing more; what arrived stays.
- **Delete source files after extraction** trashes each video once its subtitles were written and
  read back — on a share, beside a library folder's [mark](../sources/folder-mark.md). You confirm;
  without a Trash, Kaveo asks again before deleting for good — not after a send outside a library
  folder.
- A network folder's video is deleted permanently, after its own question; never after a stop.
