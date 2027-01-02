---
title: Dropping files, folders and links
description: Play a file, folder or web link by dragging it into Kaveo.
order: 15
---

## What it is for

Drag a video, a track or a folder onto Kaveo to play it without adding it to your library.

## How to use it

On Linux with Wayland, you can also drag a file or folder from an SMB share in Dolphin.
Kaveo uses your [saved connection](../sources/network-folders.md). If there is no match,
Kaveo opens connection setup.

On Wayland, drag an HTTP or HTTPS link from your browser or select and drag the address
itself. Kaveo tries to [open the web address](../watching/open-a-url.md), even if it has no
file extension. A page may take a few seconds. Links with an embedded username or password
are ignored.

1. Open Kaveo and your file manager side by side.
2. Drag a file or folder from the file manager and release it over the Kaveo window.
3. For a folder, use the [queue](../watching/next-episode.md) to see what plays next.

## Good to know

- Kaveo plays the videos and tracks directly inside the folder in filename order. Drop a subfolder separately to play its contents.
- A local disc folder opens as a single title.
- If you drop several items together, Kaveo opens the first one it can play. To play several files in sequence, drop their folder.
