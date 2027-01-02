---
title: Setting up private titles
description: Choose where they live and set a password.
order: 10
---

## What it is for

One password protects local and [network titles](hide-a-network-title.md).

![Set up your vault with a local path field, a matching path field for each server and a recovery key switch.](../images/private/set-up-dialog.webp)

## How to use it

1. Click the top bar padlock to open **Set up your vault**.
2. Under **Local vault folder**, type a full path or choose a parent folder. **Create vault**
   creates *.kaveo-vault* inside it. Existing vaults keep their original location.
3. For each server, type a folder such as */Archive* or click the folder icon. Keep */* for
   the connection root. Both fields show the automatic *.kaveo-vault* suffix on the right.
4. Fill in **Password** and **Confirm password**. Click either eye to show or hide that entry.
5. Turn on **Generate a recovery key** and click **Create vault**. Save the key somewhere
   safe using **Copy** or write it down. Tick **I have written it down** and click **Done**.

## Good to know

- Kaveo creates *.kaveo-vault* when you first hide a file on that connection.
  All categories share it. Change future destinations in [Settings › Vault](../settings/vault.md).
- Keep the local folder separate from downloads. Back up the folder, including *vault.hdr*,
  and the vault index. If an index already exists, restore the original settings and folder.
- The recovery key appears once and unlocks the vault by itself. Without it or your
  password, nobody can restore access.
