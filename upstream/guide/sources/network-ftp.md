---
title: An FTP server
description: Add a folder on an FTP server, encrypted (FTPS) or plain, and see what it lets Kaveo write.
order: 33
---

## What it is for

Connect to an FTP server and check which files Kaveo can write there.

![Verification shows the FTP test results and a warning about overwriting existing files](../images/sources/network-ftp-passed.webp)

## How to use it

1. In **Sources**, click **Connect a server**, then **FTP**. Paste *ftp://nas/media* in **Full address** and enter **User name** and **Password**. Leave **User name** empty for anonymous access.
2. Under **Security**, keep **Encrypted (FTPS)** if your server offers it.
3. Click **Test**. Under **Verification**, compare the certificate fingerprint with your server’s. Only if they match, click **Pin this certificate**. For **Plain FTP**, Kaveo asks whether to **Connect without encryption** instead.
4. Check **What this server allows**, then click **Next** to [choose folders and review your choices](network-folders.md).

## Good to know

- Use *ftp://* even for encrypted connections. Kaveo does not support *ftps://*. **Plain FTP** sends your password and files unencrypted.
- If the server accepts duplicate names, avoid writing the same file from two programs at once. One could overwrite the other.
- If the server supplies no modification times, the editor can preview a clip but cannot save an edited copy there.
