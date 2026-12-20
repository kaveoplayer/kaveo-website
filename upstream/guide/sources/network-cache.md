---
title: Keeping network files on this computer
description: Manage the network cache, update a download and recover a displaced file.
order: 34
---

## What it is for

The cache saves parts of network files on this computer so replaying or seeking uses less data.

![Settings › Library › Network cache with the cache on, a fixed size of 2 GB, the default folder, nothing used yet and Encrypt the disk cache off, and below it the Downloads group with Downloads folder set to Kaveo's data folder](../images/sources/network-cache.webp)

## How to use it

1. Open **Settings › Library › Network cache**.
2. Turn **Cache network files on this computer** off to read every file from the network each time.
3. Under **Size**, keep **Automatic** or choose **Fixed** and a size in GB.
4. Click **Change…** beside **Folder** to keep the cache on another disk.
5. Click **Clear** to empty it now.

## Good to know

- Moving the cache, turning it off or changing **Encrypt the disk cache** empties it when you save.
  Kaveo asks first. Cache changes and **Clear** work even when the downloads folder is unavailable.
- Encryption needs a password store. If it stops answering, **Start over** empties the cache and
  keeps a new key in its folder.
- **Keep on this device** saves whole files in **Downloads folder**. Clearing or moving the cache
  leaves them untouched. To replace a saved copy on supported Linux disks, right-click the title and
  choose **Download again**. This can use metered data.
- If an update keeps failing, under **Downloads** choose **Discard update if the original is intact**.
  This works offline.
  If a file moved during replacement, use **Recover file** to save it under a new name.
  Remove downloads before changing their folder. Unlock the vault to see
  encrypted copies from a previous vault. **Remove them…** requires confirmation that these may
  be the last copies.
