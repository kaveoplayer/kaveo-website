---
title: Syncing subtitles
description: Move a subtitle onto the right timing.
order: 30
---

## What it is for

Correct drifting subtitles with a reference track or two manual pins.

![Re-sync against, the first row of Tools, highlighted, with the video's own tracks listed beside it: ger, eng, spa, fre, ita, dut, pol, por, rus and vie, each marked subrip](../images/subtitles/sync-reference.webp)

## How to use it

### Line it up against a track

1. Select the subtitle file. Right-click the picture and choose **Subtitles** › **Tools** › **Re-sync against**.
2. Pick a track with the right timing. A picture track such as PGS works for local files and
   network folders. On Jellyfin, choose a text track.

### Read what it would change

![The proposal: Re-sync French (TV timing), Lined up against eng · subrip, Speed +4.27% · made for another frame rate, Lines moved 26, by +4.39 s to +25.65 s, Match 100%, with Cancel and Apply](../images/subtitles/sync-dialog.webp)

1. Kaveo shows what it would change. In a network folder this reads the whole video over
   the network. Stay on the film until the proposal appears.
2. Click **Apply** or **Cancel**.

### Pin two lines by hand

1. In the subtitle editor, click a line near the start.
2. Play to where it should appear and press **Pin this line here**.
3. Repeat near the end, then press **Fit the speed to the two pins**.

## Good to know

- To correct an internal track, [extract it first](load.md).
- If **Re-sync against** is unavailable, hover over it for the reason. Reopen the menu to
  check for tracks again, or use the two pins.
- **Apply** is permanent. A high match can still leave individual lines out of sync. **Undo** reverses a speed fit while the editor stays open.
- To fix a whole season or series at once, see [Resyncing a whole series](resync-all.md).
