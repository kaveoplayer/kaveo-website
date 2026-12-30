---
title: Locking and unlocking
description: Unlock private titles, lock them again, and change the password.
order: 30
---

## What it is for

The vault locks itself after a while so you do not have to remember, and its password can be changed
without touching the films inside.

![Settings › Vault with the vault unlocked: Lock by itself set to 15 minutes, the Also stop a hidden title that is playing switch, off, and Password and recovery key offering Change password… and New recovery key…, both ready to click.](../images/private/lock-settings.webp)

## How to use it

### Locking

1. Choose **Lock now** in the padlock menu. Kaveo asks first during playback.
   The film keeps playing while hidden titles leave the library.
2. Kaveo also locks after 15 idle minutes by default. Playback counts as activity.

### Unlocking

1. Click the padlock. If the folder check times out, reconnect the drive and click **Retry**.
   Enter your **Password** or choose **Use recovery key instead**.
2. Click **Unlock**. Your private titles are back in the library.

### Changing your password

1. Unlock the vault, then open **Settings › Vault** ([Vault](../settings/vault.md)) and click
   **Change password…** — it is greyed out while the vault is locked.
2. Enter your current password (or your recovery key), the new password twice, then click
   **Change password**.

## Good to know

- Kaveo can open a linked folder. If vault.idx or vault.hdr is a link, replace it with an
  independent copy before unlocking. A linked index also blocks backups.
  Restore a missing index or an oversized header (over 1 MiB) from this vault’s backup.
- A password change leaves the recovery key valid. To replace it, unlock the vault,
  click **New recovery key…** and give your password or old key.
- Set **Lock by itself** to 0, in **Settings › Vault**, to turn the timeout off.
- Locking protects against casual browsing. Forensic recovery may still be possible.
