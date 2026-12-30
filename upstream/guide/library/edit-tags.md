---
title: Editing music tags
description: Change titles, artists, albums and covers or write measured loudness to music files.
order: 41
---

## What it is for

Correct the tags other players see and store the loudness Kaveo measured.

![Edit tags on an album with Choose image…, shared fields and Save to files](../images/library/edit-tags.webp)

## How to use it

1. On an album or artist page, click **⋯** › **Edit tags…**. For one song, use its menu.
2. Check the files under **Choose files…**. If an album groups identical tracks, tick any additional copies you want to change.
3. Edit the fields. *Multiple values — type to replace them all* keeps each file’s value until you type.
4. Click **Save to files**. For loudness, use **⋯** › **Write ReplayGain tags…** › **Write tags**.
5. For unchanged local files, choose **⋯** › **Restore previous tags…**, select the write and click **Restore**.

## Good to know

- Enter positive track and disc numbers. For ID3, use dates like 2021-05. Genre 17 becomes Rock in ID3.
- ID3v1 and APE tags take the edit too. Kaveo skips APE before Lyrics3, DSF, DFF, MKA, WMA, AC3 and Jellyfin songs.
- **Identify album…** previews changes before writing. A different song title starts unticked.
- Network files are measured over the share. Kaveo downloads and replaces a file only if it can verify changes. The replacement uses the connection account’s permissions. Network writes cannot be undone.
