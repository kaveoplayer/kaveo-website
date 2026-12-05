---
title: When the network drops
description: What Kaveo says when a network folder's server stops answering while a title plays.
order: 16
---

## What it is for

When a title from a network folder stops reading, Kaveo holds the picture where it is and says why,
so it never looks frozen for no reason.

## How to use it

1. The middle of the screen says **Waiting for the server…**, then **Reconnecting to the server…**.

![The player's middle message over a paused picture: Reconnecting to the server… (attempt 2)](../images/sources/network-drops-reconnecting.webp)

2. When the server answers, the message goes and the title goes on from where it stopped.
3. If it stays down for about two minutes, or the file changed, it says **Playback stopped here** and why.

![The player's middle message: Playback stopped here, The server did not answer in time, and It goes on by itself when the server answers again.](../images/sources/network-drops-stopped.webp)

4. If it says **It goes on by itself when the server answers again.**, wait; otherwise click **Retry** or press Enter.

## Good to know

- A refused password offers no **Retry**: change it on **Sources**, then play the title again.
- Esc leaves the player whatever the message says.
- The statistics panel (I, then Tab to **MEDIA**) shows the connection's speed and errors.
