---
title: The folder's mark
description: How Kaveo checks the destination disk before removing a download.
order: 27
---

## What it is for

A disconnected disk can leave a writable folder behind. A copy placed there
disappears from view when the disk returns. Kaveo checks a hidden .kaveo-folder
file before removing the download.

## How to use it

On a network share, Kaveo also checks the first folder below the library
folder when importing or extracting subtitles with **Delete source files
after extraction** selected. If **Is the destination disk connected?**
appears, check the named folder on the server.

- Choose **Keep original** if you're unsure.
- Choose **Yes, verify destination** only when the right disk is present.
  Kaveo writes or adopts the mark. Retry after verification.

If the library folder's own mark changes, choose **Answer…** in the notice
or **Not recognised…** on the folder. Choose **Keep the titles** while
the disk is away. Once it's back, use **Write the mark again** or
**This is the folder now** if needed.

## Good to know

- When you hide a film, its mark can leave the folder name visible on
  the server. Kaveo warns you if only the mark remains.

- If a check fails, keep your download. When you retry, Kaveo checks for
  an identical copy before adding a version tag.
- Kaveo remembers local mount points it has seen. A disk already missing
  on first use can be hard to identify. On a share, add each disk as its
  own library folder, especially for deeper mounts.
