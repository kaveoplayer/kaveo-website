---
title: Download folders
description: File finished downloads into your libraries.
order: 30
---

## What it is for

Kaveo files finished downloads into your libraries, named by your
[templates](naming-templates.md). Kaveo never scans a download folder as a library, and anything
still downloading stays behind.

![The Download folders group in Settings: the Downloads card with Import…, the Move and By content type combos and an unticked Auto, and Add download folder… below it](../images/organizing/download-folders-settings.webp)

## How to use it

### Add a download folder

1. In **Settings › Library › Folders**, under **Download folders**, click **Add download folder…**.
2. On its card, choose **Move** or **Hardlink (keep original)** and where the files go:
   **By content type**, or one category. A category with several folders adds **Folder**: pick
   one, on a share too, or leave **Default**.
3. Click **Save**: nothing on the card counts until you do.

### Import what is in it

![The import window: one file under Need you and two under Ready to import, each with a still, its size, its date and where it will be filed, the Goes to bar below them, and Later and Import 2 at the foot](../images/organizing/download-folders-preview.webp)

1. Click **Import…**. If Kaveo asks, pick the library folder for each kind, then **Preview**.
2. Answer any file under *Need you* ([Fixing an import](fix-an-import.md)), then click **Import**
   at the foot.

## Good to know

- **Hardlink (keep original)** keeps your torrent client seeding, but only within one drive: others
  are skipped, not copied.
- Kaveo never overwrites a file at the destination; one it cannot name waits under *Need you*.
- A file copied to another drive or a share is deleted here once checked beside the folder's
  [mark](../sources/folder-mark.md).
- A folder that cannot take files now says why; its files wait here.
- If your **Folder** leaves the category, **Auto** waits and says so; **Import…** shows **Default**.
- **Later** moves nothing.
- With **Auto** ticked and saved, imports need no preview. A file Kaveo cannot identify stays
  behind; a message offers **Review…** or **Don't ask again**.
