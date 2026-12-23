---
title: An FTP server
description: Add a folder on an FTP server, encrypted (FTPS) or plain, and see what it lets Kaveo write.
order: 33
---

## What it is for

Add a folder on an FTP server — a NAS, a router's disk, a hosting account — as a
[network folder](network-folders.md).

![The Add a network folder dialog for an FTP server: Security Encrypted (FTPS), Folder on the server /media, and after Test It works, with What this server allows saying that the server does not refuse a name already taken](../images/sources/network-ftp-passed.webp)

## How to use it

1. In **Add a network folder**, pick **FTP**, paste *ftp://nas/media* in **Full address**, then enter **User name** and
   **Password**. Leave **User name** empty to sign in as anonymous.
2. Under **Security**, keep **Encrypted (FTPS)** if your server offers it.
3. Click **Test**. The first time, compare the certificate's fingerprint with your server's, then
   click **Pin this certificate**. With **Plain FTP**, click **Connect without encryption** instead.

## Good to know

- With **Plain FTP**, the password and every file travel unencrypted; the card says so. Until you
  accept that, the card says **Needs your answer**, with **Connect without encryption…**.
- Under *What this server allows*, a server that does not refuse a name already taken is said:
  Kaveo looks before writing, and asks before replacing a file.
- A server that gives no file time cannot prove a clip unchanged while Kaveo reads it: the
  editor still plays and previews a clip there, but does not save an edited copy of it, and says
  why.
- Addresses starting with ftps:// are not supported yet: use ftp://.
