---
title: Network folders
description: Add a shared folder on a NAS or another computer (SMB, WebDAV, SFTP, FTP or an S3 bucket) to a category.
order: 15
---

## What it is for

Kaveo shows the films, series and music of a shared folder on your network in one of your
categories.

![The Network folders section of the Sources page: Living room NAS, Online, with Films in Movies holding 2 titles and Series in Series holding 1](../images/sources/network-folders-card.webp)

## How to use it

![The Add a network folder dialog at its connection step: Name, Server, Port, Share, User name, Password and Domain, then Test, with Next waiting for a Test that passes](../images/sources/network-folders-form.webp)

1. Click **Sources**, then **Connect a server** and **SMB**, **WebDAV**,
   [**SFTP**](network-sftp.md) or [**FTP**](network-ftp.md) — or, with an empty library, click
   **Add a network folder**.
2. Fill in **Server**, **Share** (or **Folder on the server**), **User name** and **Password**,
   click **Test**, and answer if Kaveo asks to trust something. At **It works**, click **Next**.
3. Open your folder (**Up one folder** goes back), then click **Next**.
4. Pick a category, or **A new category** and its name, and click **Add folder**.

![The folder step of the same dialog: the share's address, Up one folder, and its folders Films and Series](../images/sources/network-folders-folder.webp)

## Good to know

- Kaveo reads it when added and at each start: films with poster, NFO, subtitles and trailer;
  albums with tags and covers (metered: after **Read tags**); lyrics as a track plays;
  **Personal** photos and videos; **Podcasts** shows on their page;
  [discs](disc-images.md).
- The folder's chip and category row say how the scan went, or why it was **not reached** (see
  *When a network folder can't be reached*). One that answers empty keeps its titles until you
  choose, under **Empty folder…**.
- A title played from one, or from [its address](network-address.md), is kept in **Recently
  played** and resumes where you stopped; the next episode follows.
- The password stays in your password store; nothing is saved before **Add folder**.
- A new server address asks whether it is the same server; **Same server** keeps where you stopped.
