---
title: Editing music tags
description: Change what your music files say — titles, artists, album, cover — and write their loudness into them.
order: 41
---

## What it is for

Correct the tags in your music files, so every player shows the same thing, and store the loudness
Kaveo measured.

![The Edit tags dialog on an album: the cover with Choose image…, the shared fields, and Save to files](../images/library/edit-tags.webp)

## How to use it

1. On an album's or artist's page, click **⋯** › **Edit tags…**; for one song, use its menu.
2. Change the fields; with several songs, one reading *Multiple values — type to replace them all* is kept unless you type in it.
3. Click **Save to files**.
4. To store loudness, click **⋯** › **Write ReplayGain tags…**, then **Write tags**.
5. To undo a write, click **⋯** › **Restore previous tags…** where you made it, choose it, then **Restore**.

## Good to know

- Only changes are written, never half a file; a file changed after a write is not restored.
- An ID3v1 or APE tag at the end takes the edit too, or the file stays as it was, the message naming it.
- A file with an APE tag before a Lyrics3 block is left alone; clean them in another editor first.
- In **Identify album…**, **Use this and write to the files…** shows every change first; a song moved to a track titled otherwise starts unticked.
- DSF, DFF, MKA, WMA, AC3 and Jellyfin songs are listed and left alone.
- A network song is measured by reading from the share; a write downloads it, edits it here and sends it back whole if unchanged since read. The new file is the connection account's, without the original's permissions. A server unable to tell a change is skipped. Its tags cannot be restored.
