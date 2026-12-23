---
title: Network folders
description: Find a server or add a shared folder to a category by hand.
order: 15
---

## What it is for

Add films, series or music from a shared folder on a NAS or another computer.

![A saved connection with two folders in the library](../images/sources/network-folders-card.webp)

## How to use it

1. Open **Sources** and click **Connect a server**. In an empty library you can also choose **Add a network folder**.

![Find network servers and the manual connection choices](../images/sources/network-folders-chooser.webp)

2. Click **Find network servers** and check the result, including [Jellyfin](jellyfin.md). For manual entry choose **SMB**, **WebDAV**, [**SFTP**](network-sftp.md), [**FTP**](network-ftp.md) or [S3](network-s3.md).

![The connection fields and Test button](../images/sources/network-folders-form.webp)

3. Type or paste a **Full address** such as *smb://nas:445/Movies/Drama*, *nas/Movies/Drama* or *\\\\nas\\Movies\\Drama*. Without a scheme, Kaveo uses the selected protocol. Windows paths select SMB. Leave the port blank for its default. Editing **Server** or **Shared folder name** updates the address. Enter credentials separately. Leave **Windows domain (optional)** blank for a local NAS account. Click **Test**, then **Next**.

![The folders available on the share](../images/sources/network-folders-folder.webp)

4. Check the folder. For the entire share, go up to *Movies*. Click **Next**. Choose a category or **A new category**, then click **Add folder**.

## Good to know

- Mouse Back returns one step. Results are temporary. A familiar name does not prove identity. **Stop searching** leaves manual entry available. HTTP sends data without encryption.
- Nothing is saved before **Add folder**. The password stays in your password store. **Same server** preserves your history when the address changes.
- Check [folder status](network-status.md) after restarting. For an unidentified server, click **Retry** on a trusted network to resume scans.
