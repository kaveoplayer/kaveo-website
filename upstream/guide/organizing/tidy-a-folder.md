---
title: Tidying a folder
description: Rename what is already in your library to match your templates.
order: 20
---

## What it is for

Changing templates leaves files untouched. Folder previews include all visible local copies, even
when grouped. A card renames only its selected file.

![The Normalize library preview: 5 to move, 0 already organized, 0 conflicts above Select all and Select none, then ticked rows each carrying a file name, its size, Fix… and the name it would be given, with Cancel and Apply (moves files on disk) at the foot](../images/organizing/tidy-a-folder-preview.webp)

## How to use it

1. Click **Normalize…** beside a library folder in **Settings › Library › Folders**, or beside a
   category's folder in **Settings › Library › Categories**. For one file,
   right-click its card or its row on the series page and choose **Rename / normalize…**.
2. **Cancel** during *Preparing the preview* stops the scan without moving files.
3. Under *Normalize library*, untick rows or use **Select all** /
   **Select none**.
4. Correct a row with **Fix…**, then click **Re-plan**.
5. Click **Apply (moves files on disk)**, or **Apply (moves files on the server)** for a network
   folder. During a network rename, the selection is locked. **Stop** requests cancellation.

## Good to know

- **Select all** and **Copy all errors** include errors outside the visible list.
- Subtitles, artwork, NFO files, saved positions, *Recently played* cards and manual movie
  groups follow the rename. Importing with **Hardlink (keep original)** leaves favorites
  and corrections on the original.
- Each conflict shows its reason. See [Fixing an import](fix-an-import.md).
- In a [network folder](../sources/network-folders.md), Kaveo checks for name conflicts
  and leaves empty folders in place. Rejected subtitles keep their names.
- Local downloads stay in place. Kaveo may refuse a rename if it cannot verify a download.
  An unconfirmed rename leaves the affected download unavailable. See
  [Keeping network files on this computer](../sources/network-cache.md).
