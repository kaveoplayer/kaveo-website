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

2. Click **Find network servers**. Check the address, port and protocol. From **Sources**, you can also select a [Jellyfin](jellyfin.md) result to open its sign-in form. For manual entry, choose **SMB**, **WebDAV**, [**SFTP**](network-sftp.md), [**FTP**](network-ftp.md) or [S3](network-s3.md).

![The connection fields and Test button](../images/sources/network-folders-form.webp)

3. Edit the suggested name if needed. When available, choose **IP address** or **DNS name**. If your computer cannot resolve the name, switch back to the IP. Enter the share or folder and any login details. Click **Test**. At **It works**, click **Next**.

![The folders available on the share](../images/sources/network-folders-folder.webp)

4. Open your folder and click **Next**. Choose a category or **A new category**, then click **Add folder**.

## Good to know

- Results are temporary. A familiar name does not prove identity. **Stop searching** leaves manual entry available. HTTP sends data without encryption.
- Nothing is saved before **Add folder**. The password stays in your password store. **Same server** preserves your history when the address changes.
- Check [folder status](network-status.md) after restarting. For an unidentified server, click **Retry** on a trusted network to resume scans.
