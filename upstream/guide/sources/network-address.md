---
title: Open a network address
description: Play a file from an SMB, WebDAV, SFTP or FTP address given on the command line.
order: 19
---

## What it is for

Open a file on your network by its address — the one a file manager shows for a shared folder —
without looking for it in your library.

## How to use it

1. Start Kaveo with the address from the [command line](../command-line.md).

2. If one of your [network folders](network-folders.md) is on that server, signed in as the user in
   the address (if it names one), the file plays and resumes where you stopped.
3. If none is, **Add a network folder** opens with the server, port, share, user name and folder
   filled in. Type the password, click **Test**, then **Next**: the file's folder is shown first.

## Good to know

- SMB, WebDAV, SFTP and FTP addresses work. In an SFTP or FTP address, a path after *~* starts at
  the folder you sign in to; any other starts at the server's top folder.
- An address that names a folder, or a file Kaveo can't play, opens [the browser](network-browse.md)
  there.
- A password written in the address is never kept: the form asks for it.
- With Kaveo already open, the address plays in that window.
- Full screen applies when the file plays; other options given with an address, such as looping
  or queueing, are ignored.
