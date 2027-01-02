---
title: Subtitle delay
description: Shift every line of a subtitle while you watch, and keep that timing.
order: 35
---

## What it is for

Shift every line together. Pause to check timing.

## How to use it

1. Right-click the picture, open **Subtitles**, and point at **Timing**.
2. Adjust by 50 or 500 ms. Positive values show lines later, negative values earlier. **Reset** returns to zero.
3. Use **Z** and **X** for 50 ms steps, **Shift+Z** and **Shift+X** for 500 ms.

### Keep the timing beyond this video

1. In a library episode, **Apply to the whole series** sets this language’s default.
2. **Apply to the subtitle file…** updates the subtitle and its [saved copy](save.md) after confirmation.

### Recover an older extraction

If subtitles extracted from a local TS or M2TS video run late, open **Subtitles** › **Tools** ›
**Extract another copy…** and choose the track. The new copy starts at zero delay. Select it
under **Beside the video** to check it. Your earlier files stay intact.

## Good to know

- Changes take effect immediately. Saving takes a moment.
- Each subtitle keeps its delay, overriding the series default.
- To write an embedded track, choose **Tools** › **Extract from this file** first.
  The extracted file includes the delay, so the control returns to zero.
- On Linux, Kaveo can read SubRip subtitles up to 10 seconds ahead in local MKV files.
  If lines disappear, extract the track first.
- A private title does not remember its delay.
