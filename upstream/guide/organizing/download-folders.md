---
title: Import folders
description: File finished downloads into your libraries.
order: 30
---

## What it is for

Kaveo files completed downloads from outside your library using [templates](naming-templates.md).

![The Import folders group in Settings: the Downloads card with Import…, the Move and By content type combos and an unticked Auto, and Add import folder… below it](../images/organizing/download-folders-settings.webp)

## How to use it

### Add an import folder

1. In **Settings › Library › Folders**, under **Import folders**, click **Add import folder…**.
2. Choose **Move** or **Hardlink (keep original)** and a destination,
   **By content type**, or one category. For multiple folders, select a **Folder** (including shares) or keep **Default**.
3. For background imports, enable **Auto** and click **Save**.

### Preview and import

![The import window: one file under Need you and two under Ready to import, each with a still, its size, its date and where it will be filed, the Goes to bar below them, and Later and Import 2 at the foot](../images/organizing/download-folders-preview.webp)

1. Click **Import…** even with **Auto** on. If prompted, choose destinations and click **Preview**.
2. [Resolve](fix-an-import.md) files under *Need you*, then click **Import**.

## Good to know

- **Select all** and **Copy all errors** include errors outside the visible list.
- Keep the private folder separate. Kaveo skips private subtitles and disc folders containing it.
- **Hardlink (keep original)** keeps torrents seeding. It skips destinations on other drives.
- **Auto** collects [conflicts](fix-an-import.md) across folders. It reports missing naming fields
  once per file each session. Unfinished downloads stay behind.
- A file copied to another drive or a share is deleted here once checked beside the folder's
  [mark](../sources/folder-mark.md).
- Kaveo explains unavailable folders. If your **Folder** leaves the category, **Auto** waits.
  **Import…** shows **Default**.
- **Later** or **Esc** discards your choices without moving files. Click **Import…** to rescan unresolved files.
- A file Kaveo cannot identify stays behind. Choose **Review…** or **Don't ask again**.
  If busy, retry **Review…** after import finishes. Your manual **Move** or **Hardlink (keep original)** choice stays selected.
