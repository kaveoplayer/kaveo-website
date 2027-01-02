---
title: Vault
description: Where private titles live, when the vault locks itself, and its two credentials.
order: 40
---

## What it is for

Use **Settings › Vault** to set up private storage, choose where network files go and control
when the vault locks.

![Vault settings with the local folder, automatic lock, credentials and a network destination.](../images/settings/vault.webp)

## How to use it

1. Click **Create vault…** to [set up the local folder](../private/set-up.md). Its location is
   fixed after setup.
2. Set **Lock by itself** in minutes (15 by default, 0 for never). To stop playback on lock,
   enable **Also stop a hidden title that is playing**.
3. Under **Network folders**, type a writable folder such as */Archive* or click the folder icon.
   Choose a folder separate from your library. Type */* or reset the row to use the connection root.
   The *.kaveo-vault* suffix on the right is added automatically.
4. Click **Save**. All categories on that connection share the destination.

## Good to know

- Kaveo creates *.kaveo-vault* on the first [move to that network destination](../private/hide-a-network-title.md).
  Earlier copies stay in place.
- Unlock first to [change your password or recovery key](../private/lock.md). Both changes apply immediately.
- *Vault folder not reachable*, in red, means the drive it lives on is not mounted.
