---
title: An SSH server (SFTP)
description: Trust an SSH server by its key, and sign in with a password, a key file or your SSH agent.
order: 31
---

## What it is for

Add a folder on a server you reach with SSH — a NAS, a computer, a rented server — as a
[network folder](network-folders.md).

![The Add a network folder dialog for an SFTP server: Folder on the server media, Sign in with Password, and after Test the question This computer does not know the server's SSH key yet, with its fingerprint, Pin this key and Not now](../images/sources/network-sftp-question.webp)

## How to use it

1. In **Add a network folder**, pick **SFTP**, paste *sftp://nas/~/media* in **Full address** and enter **User name**. Leave
   **Folder on the server** empty for your home folder, or type one such as */srv/media*.
2. Under **Sign in with**, pick **Password**, **Key file** (its file, and its passphrase if it has
   one) or **SSH agent**.
3. Click **Test**. The first time, Kaveo shows the server's key: compare it with the one your server
   shows, then click **Pin this key** — Kaveo tests again by itself.

## Good to know

- A card reading **Needs your answer** has a key nobody pinned yet: click **Confirm the server**.
  If the server's key changes, Kaveo refuses it. Only if you know why, click **Forget this key** in
  the connection's form and pin the new one; you are asked for the password again.
- A server that asks more than one question at sign-in (a code, for example) needs a key file or the
  agent. Prefer an ed25519 key to an RSA one.
- A link in the folder that leads outside it is never followed.
