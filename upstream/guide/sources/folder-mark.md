---
title: The folder's mark
description: How Kaveo tells a library folder from an empty one when its disk is away, and what it asks.
order: 27
---

## What it is for

A disk that is not mounted leaves its folder empty — on a server or on this computer — and it
still takes files. A file imported there would be lost from sight once the disk is back. So Kaveo
leaves a small hidden file, .kaveo-folder, in each library folder it imports into, network or
local, and moves a download only when its copy is checked beside that mark.

## How to use it

Nothing to do. If the mark is missing, imports into the folder wait and its row says **not
recognised**: a network folder's card on the Sources page, a local folder's row under **Settings ›
Library › Folders**. Click **Not recognised…** and choose:

- **Keep the titles** — the disk is away; Kaveo asks nothing more until the mark is back.
- **This is the folder now** — Kaveo leaves its mark there and reads the folder again.

## Good to know

- Deleting the mark is safe: Kaveo only asks again.
- A folder that refuses the mark still gets copies, and your downloads stay too.
- One case cannot be told: a folder Kaveo never saw with anything in it — on this computer, with
  no title in it; on a share, also one whose last title Kaveo itself removed — its disk away the
  first time you import.
- Make the library folder the disk's own folder, or one inside it: a folder above the disk holds its
  mark on the other drive, so the mark cannot tell when the disk is away.
