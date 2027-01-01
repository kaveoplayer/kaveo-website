---
title: Setting up private titles
description: Choose where they live and set a password.
order: 10
---

## What it is for

Before you can hide anything, Kaveo needs a vault: a folder to keep hidden titles in, and a password
to lock it with.

![Set up your vault with an editable folder path, an eye button in each password field and an option to generate a recovery key.](../images/private/set-up-dialog.webp)

## How to use it

1. Click the padlock icon in the top bar. With no vault yet, it opens **Set up your vault**.
2. Keep the suggested **Local vault folder**, enter a full path or click the folder icon.
3. Fill in **Password** and **Confirm password**. Click the eye in either field to check that
   entry, then click again to hide it. Turn on **Generate a recovery key**, then click **Create vault**.
4. Write down the recovery key — shown once, with **Copy** to put it on the clipboard — then tick
   **I have written it down** and click **Done**.

## Good to know

- One password covers local and [network titles](hide-a-network-title.md). Choose a destination
  for each connection in [Settings › Vault](../settings/vault.md).
- Keep a backup of the local vault folder, including *vault.hdr*, and the vault index.
  If an index already exists, restore the original settings and folder.
- Your password is never stored, not even as a hash. Without it and without the recovery key, nothing
  inside can ever be opened again — nobody can reset it for you.
- The recovery key unlocks the vault on its own, independently of the password, so keep it somewhere
  safe.
- The vault folder cannot be inside the downloads folder, nor hold it: Kaveo says so under the
  form and does not create the vault there.
