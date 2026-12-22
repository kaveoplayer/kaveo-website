---
title: Import folders
description: File finished downloads into your libraries.
order: 30
---

## What it is for

Kaveo files finished downloads into your libraries, named by your
[templates](naming-templates.md). Kaveo never scans an import folder as a library, and anything
still downloading stays behind.

![The Import folders group in Settings: the Downloads card with Import…, the Move and By content type combos and an unticked Auto, and Add import folder… below it](../images/organizing/download-folders-settings.webp)

## How to use it

### Add an import folder

1. In **Settings › Library › Folders**, under **Import folders**, click **Add import folder…**.
2. On its card, choose **Move** or **Hardlink (keep original)** and where the files go:
   **By content type**, or one category. A category with several folders adds **Folder**: pick
   one, on a share too, or leave **Default**.
3. Click **Save** for background imports.

### Import what is in it

![The import window: one file under Need you and two under Ready to import, each with a still, its size, its date and where it will be filed, the Goes to bar below them, and Later and Import 2 at the foot](../images/organizing/download-folders-preview.webp)

1. Click **Import…**. If Kaveo asks, pick the library folder for each kind, then **Preview**.
2. [Resolve](fix-an-import.md) files under *Need you*, then click **Import**.

## Good to know

- **Hardlink (keep original)** keeps your torrent client seeding, but only within one drive: others
  are skipped, not copied.
- Kaveo never overwrites files. Unidentified files wait under *Need you*.
- A file copied to another drive or a share is deleted here once checked beside the folder's
  [mark](../sources/folder-mark.md).
- Kaveo explains why a folder is unavailable.
- If your **Folder** leaves the category, **Auto** waits and says so; **Import…** shows **Default**.
- **Later** or **Esc** closes the preview without moving files, even during updates.
- Automatic imports skip the preview. If an unsaved category edit changes
  the destination, **Import…** previews it before moving files.
- A file Kaveo cannot identify stays behind. A message offers **Review…** or **Don't ask again**.
