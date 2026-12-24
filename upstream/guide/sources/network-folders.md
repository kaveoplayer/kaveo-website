---
title: Network folders
description: Find a server or add a shared folder to a category by hand.
order: 15
---

## What it is for

Use one NAS connection for multiple categories.

![A saved connection with two folders in the library](../images/sources/network-folders-card.webp)

## How to use it

1. Open **Sources** and click **Connect a server**.

![Find network servers and the manual connection choices](../images/sources/network-folders-chooser.webp)

2. Click **Find network servers** and check the result, including [Jellyfin](jellyfin.md). For manual entry choose **SMB**, **WebDAV**, [**SFTP**](network-sftp.md), [**FTP**](network-ftp.md) or [S3](network-s3.md).

![The connection fields and individual checks after a successful Test](../images/sources/network-folders-form.webp)

3. Paste *smb://nas/data/media* in **Full address**. **Server** becomes *nas* and **Shared folder path** becomes *data/media*. Enter credentials separately. Leave **Windows domain (optional)** blank for local accounts. Click **Test**. Scroll to review the checks after *It works*, then click **Next**.

![The folders available on the share](../images/sources/network-folders-folder.webp)

4. Open *Films*, click **Choose this folder** and select the movies category.
5. Check **Choose another folder on this server after adding this one** and click **Add folder**. Open *Series*, click **Add this folder…** and select the series category. Leave the box unchecked on the last folder.
6. To add more later, click **Browse** on the saved connection.

## Good to know

- Mouse Back returns one step. Results are temporary. A familiar name does not prove identity. **Stop searching** leaves manual entry available. HTTP sends data without encryption.
- Nothing is saved before **Add folder**. The password stays in your password store. **Same server** preserves your history when the address changes.
- Check [folder status](network-status.md) after restarting. For an unidentified server, click **Retry** on a trusted network to resume scans.
