---
title: Subtitle delay
description: Shift every line of a subtitle while you watch, and keep that timing.
order: 35
---

## What it is for

Shift all lines together. Pause a seekable video to check a change on the same frame.

## How to use it

1. Right-click the picture, open **Subtitles**, and point at **Timing**.
2. Adjust by 50 or 500 ms. Positive values show lines later, negative values earlier. **Reset** returns to zero.
3. Or press **Z** and **X** for 50 ms steps, **Shift+Z** and **Shift+X** for 500 ms. The value shows
   in the top-right corner.

### Keep the timing beyond this video

1. **Apply to the whole series** sets the default for this language across the show.
   Choose a library episode. Files marked *sw* and *swa*, for example, share the Swahili default.
2. **Apply to the subtitle file…** writes it into the subtitle, and into the file you saved it to, so
   other players get it too — see [Saving a subtitle](save.md). Kaveo asks first.

## Good to know

- Changes take effect immediately. Kaveo saves rapid adjustments together after a short pause.
  A forced shutdown can lose the latest adjustment.
- Each subtitle keeps its own timing. An episode’s own delay takes priority over the series default.
- To write an embedded track, choose **Tools** › **Extract from this file** first.
  The extracted file includes the delay, so the control returns to zero.
- Jumping through the video respects each subtitle file's delay. If a large negative offset leaves gaps on an embedded track, extract it first.
- A private title does not remember its delay.
