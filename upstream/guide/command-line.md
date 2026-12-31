---
title: Command line
description: Start Kaveo on a file, a folder, a web address or a network address from a terminal.
order: 90
---

## What it is for

Start Kaveo from a terminal.

## How to use it

1. Give Kaveo a path: it plays a video, or shows a photo.

   ```
   kaveo "Big Buck Bunny.mkv"
   ```

2. A web stream or video page plays; a [network address](sources/network-address.md) plays,
   or opens its server's setup.

   ```
   kaveo https://example.com/film.m3u8
   ```

3. Add `--play-folder`, and it plays every video in that folder, in file-name order.

   ```
   kaveo --play-folder "Season 1"
   ```

4. `--enqueue` queues the file or starts playback if Kaveo is closed.

   ```
   kaveo --enqueue "Season 1/Episode 2.mkv"
   ```

5. `--translate` queues files and folders for translation without playing them.

   ```
   kaveo --translate "Season 1" "Film (2016).mkv"
   ```

6. `--loop` [repeats](watching/loop.md) a video, folder or playlist across restarts.
   `--fullscreen` starts playback full screen.

   ```
   kaveo --loop --fullscreen "Shop music"
   ```

7. With Kaveo closed, `--restore` and a [backup](settings/backup.md) file restore it before Kaveo opens.

   ```
   kaveo --restore "kaveo-backup-2026-10-08-1200.zip"
   ```

## Good to know

- The first window owns your library, history and settings. Relaunching raises it,
  forwards a web address or plays a file and reports progress.
  **Library in the first window** identifies the second player.
- For an import, use `--action hardlink` to keep the original or `--action move` to
  move it. Omitting `--action` moves the file. A missing or invalid value stops the command.
- `kaveo --version` prints the version. Unknown options, including `--help`, are ignored.
- Everything but translating is also in your file manager's **Kaveo** menu — see
  [From your file manager](file-manager.md).
