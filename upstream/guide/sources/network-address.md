---
title: Open a network address
description: Play a file from an SMB, WebDAV, SFTP or FTP address given on the command line.
order: 19
---

## What it is for

Play a network file by its address without looking for it in your library.

## How to use it

1. Start Kaveo with an SMB, WebDAV, SFTP or FTP address from the [command line](../command-line.md). If Kaveo is already open, it uses that window.
2. If a [saved connection](network-folders.md) reaches the file as the user in the address, playback resumes where you stopped.
3. Otherwise, **Add a network folder** opens with the connection details filled in. Enter your password and click **Test**.
4. Check the results under **Verification** and click **Next**. The file’s folder opens first. To keep it, click **Choose this folder**, select a category, then click **Review** and **Confirm and scan**.

## Good to know

- For secure WebDAV and FTP, Kaveo uses the certificates your system trusts. If you saved a server fingerprint, the certificate must still match it.
- For SMB, Kaveo checks whether the server recognises the same file with different capitalisation. If it can confirm the match, the address and the browser share a resume position. Offline, use the exact name you downloaded.
- If the address points to a folder or a file Kaveo cannot play, it opens [the browser](network-browse.md) there.
- Kaveo never keeps a password from the address. For SFTP and FTP, a path after *~* starts in your home folder. Other paths start at the server’s root.
- Full screen applies when the file plays. Other playback options such as looping are ignored.
