---
title: The folder's mark
description: How Kaveo tells a library folder from an empty one when its disk is away, and what it asks.
order: 27
---

## What it is for

A disk that is not mounted leaves its folder empty, on a server or here, and it still takes
files. A file imported there would be lost from sight once the disk is back. So Kaveo
leaves a small hidden file, .kaveo-folder, in each library folder it imports into, network or
local, and moves a download only when its copy is checked beside it. **Extract subtitles** and
hiding ask it too.

## How to use it

If the mark is missing, imports into the folder wait and its row says **not
recognised**: a network folder's card on the Sources page, a local folder's row under **Settings ›
Library › Folders**. Click **Not recognised…** and choose:

- **Keep the titles** — the disk is away; Kaveo asks nothing more until the mark is back.
- **This is the folder now** — Kaveo leaves its mark there and reads the folder again.

## Good to know

- Deleting the mark is safe: Kaveo asks.
- A folder that refuses the mark still gets copies; your downloads stay too.
- On this computer Kaveo remembers where a disk was mounted in a library folder, and waits
  while it is away. Files moved onto this computer, or a disk removed for good? Choose **This is
  the folder now**.
- What cannot be told: a disk away at the first import — here, into a folder never read with the
  disk there; on a share, one never seen holding anything, or emptied by Kaveo.
- On a share, make the library folder the disk itself.
