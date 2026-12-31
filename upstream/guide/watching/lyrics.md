---
title: Lyrics
description: Read the words of a song while it plays, the line being sung lit up.
order: 38
---

## What it is for

Follow the words of a song as it plays, and jump to any line.

![The player on a track: the cover on the left, the lyrics on the right with the line being sung in white and the others dimmed, and the playback bar at the bottom](../images/watching/lyrics.webp)

## How to use it

1. Play a track that has lyrics. They appear beside the cover by themselves.
2. When the lyrics are timed, the line being sung is lit and the column scrolls to keep it in view.
3. Click a line to play the song from there.
4. Scroll with the mouse wheel to read ahead; then the column follows the song again.
5. To hide the lyrics, click the microphone button on the playback bar. Click it again to bring them
   back; Kaveo remembers your choice, even after you close it.

## Good to know

- Kaveo reads a lyrics file named like the track, beside it (LRC, enhanced LRC or plain text),
  and the lyrics stored inside the track — in a [network folder](../sources/network-folders.md) too.
- When a track has both timed and plain lyrics, the timed ones are shown.
- The **Lyrics** [layout](now-playing.md) shows them larger.
- A track without lyrics has no microphone button.
- Music on a [Jellyfin server](../sources/jellyfin.md) shows the lyrics the server found for it.
  The server ignores an offset line, so lyrics that rely on one run late there.
- With a convolution filter, the first line waits for playback to advance. To shift all lines, adjust the offset in the lyrics file.
- A track without lyrics gets LRCLIB's, unless **Lyrics online** is turned off in **Settings › Metadata**.
