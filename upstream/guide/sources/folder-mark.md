---
title: The folder's mark
description: How Kaveo tells a library folder from an empty one when its disk is away, and what it asks.
order: 27
---

## What it is for

A disk that is not mounted leaves its folder empty, on a server or here, and it still takes
files. A file imported there would be lost from sight once the disk is back. So Kaveo
leaves a small hidden file, .kaveo-folder, in each library folder it imports into, network or
local, and moves a download only when its copy is checked beside it.

## How to use it

If the mark is missing, imports into the folder wait and a notice says so, with **Answer…**;
the library page keeps it until you answer. The folder's row (Sources, or **Settings › Library ›
Folders**) offers **Not recognised…** too. Choose:

- **Keep the titles** — the disk is away; nothing more is asked until the mark is back.
- **Write the mark again** — this is the folder: Kaveo writes its mark and reads it again
  (**This is the folder now** for another folder's mark).

## Good to know

- Deleting the mark is safe.
- A folder that refuses the mark gets copies; your downloads stay.
- On this computer Kaveo remembers where a disk was mounted in a library folder, and waits
  while it is away. Files moved onto this computer, or a disk removed for good? Choose **This is
  the folder now**.
- What cannot be told: a disk away at the first import — here, into a folder never read with the
  disk there; on a share, one never seen holding anything, or emptied by Kaveo.
- On a share, make the library folder the disk itself.
