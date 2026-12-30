---
title: Audio
description: Where the sound goes, exclusive access, passthrough, DSD, the device's own volume, downmixing to stereo, and the pitch at another speed.
order: 50
---

## What it is for

Choose an output and audio formats in **Settings › Audio**.

![Settings with Audio chosen in the rail: Play audio on, Exclusive output off, Bitstream passthrough on, DSD output with its note that DSD is converted to PCM here, and Downmix to stereo on Automatic](../images/settings/audio.webp)

## How to use it

1. **Exclusive output** reserves the default or selected **Audio output device** for bit-perfect playback.
2. **Bitstream passthrough** sends Dolby and DTS to a receiver untouched.
3. **DSD output**: DSF and DFF reach a DAC as DSD only with **Exclusive output**.
4. **Downmix to stereo**: **Automatic** folds only for a narrower output (an HDMI receiver is asked).
5. **Volume control** on **Output device** is bit-perfect below 100 %
   ([Volume](../watching/volume-and-dynamics.md)).
6. **Sync offset for this output** corrects headset lag.
7. Under **Preferred audio languages**, choose **Add language**. Drag to reorder.
8. Disable **Keep pitch when changing speed** to raise pitch with speed.

## Good to know

- **DoP (DSD over PCM)**: only for a DAC that decodes it; others play noise. With DSD to the
  DAC, volume, the equalizer, crossfade and the visualizer do not apply.
- Sound server outputs use PCM without **Exclusive output** or **Bitstream passthrough**.
- If Linux detects no HDMI receiver, reconnect it or change **Audio output device**, then reopen the title.
- A rate the device lacks is converted and reported.
- Kaveo picks the first available preferred language, excluding commentary and audio description.
- A Bluetooth output cannot be taken; **Exclusive output** says so.
- **Use a different setting for this output** gives an output its own downmix rule.
- Everything waits for **Save** ([Saving changes](saving.md)).
