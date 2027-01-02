---
title: Command line
description: Start Kaveo on a file, a folder, a web address or a network address from a terminal.
order: 90
---

## What it is for

Start Kaveo from a terminal.

## How to use it

1. Open a video or photo.

   ```
   kaveo "Big Buck Bunny.mkv"
   ```

2. Play a web stream or video page. A [network address](sources/network-address.md) may open server setup.

   ```
   kaveo https://example.com/film.m3u8
   ```

3. `--play-folder` plays videos in filename order.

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

7. Close Kaveo before restoring a [backup](settings/backup.md).

   ```
   kaveo --restore "kaveo-backup-2026-10-08-1200.zip"
   ```

## Good to know

- The first window owns your library, history and settings. Relaunching raises it,
  forwards a web address or plays a file and reports progress.
  **Library in the first window** identifies the second player.
- Imports move files by default (`--action move`). Keep originals with `--action hardlink`. Missing or invalid values stop the command.
- `kaveo --info "Film.mkv"` prints [Properties](library/properties.md) without a window. Add `--json` for structured output. A series or album folder needs a catalog entry. Check paths and photo coordinates before sharing.
- `kaveo --version` prints the version. Unknown options, including `--help`, are ignored.
- See also [From your file manager](file-manager.md).
