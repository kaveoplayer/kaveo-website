---
title: Network folders
description: Connect to a server once, assign folders to categories and review them before scanning.
order: 15
---

## What it is for

Connect to a NAS once and choose which folders to scan together.

![One saved connection with two folders in the library](../images/sources/network-folders-card.webp)

## How to use it

1. Open **Sources** and click **Connect a server**.

![Find network servers and the manual connection choices](../images/sources/network-folders-chooser.webp)

2. Click **Find network servers** to discover shares and [Jellyfin](jellyfin.md) servers. Verify the address. For manual entry, choose **SMB**, **WebDAV**, [**SFTP**](network-sftp.md), [**FTP**](network-ftp.md) or [**S3**](network-s3.md).
3. For SMB, paste *smb://nas/data/media* in **Full address**. Enter credentials separately. Click **Test**, check the results under **Verification**, then click **Next**.

![Individual checks after a successful connection test](../images/sources/network-folders-form.webp)

4. Click **+** to assign a category or name **A new category**. Arrows continue from the hovered row. **Enter** selects, **Esc** cancels. Click ✓ to edit.

![The assignment menu with categories and other uses for Films](../images/sources/network-folders-folder.webp)

5. In **Review**, use **Edit** beside the server or an assignment, or click **Back** to add folders. Save with **Confirm and scan** or, without categories, **Confirm**.

![Two category assignments ready to review before saving](../images/sources/network-folders-review.webp)

## Good to know

- Scroll each pane independently. Hover over the path for the full address. The up arrow opens the parent and is disabled at the root. Click the share to return there. **Find a folder here** filters this level. **Choose this folder** assigns it.
- Only category folders are scanned. **Downloads** opens files from **Sources**. To import them, mount the share on your computer and [add the folder to Import folders](../organizing/download-folders.md). **Vault** applies only to files you make private later. **Podcast downloads** changes the destination for new episodes.
- A familiar name does not prove identity. HTTP sends data unencrypted. After restarting, click [**Retry**](network-status.md) only on a trusted network.
