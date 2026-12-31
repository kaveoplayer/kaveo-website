---
title: Synchronization
description: Choose which personal activity Kaveo can share with your Jellyfin accounts.
order: 123
---

## What it is for

Share favorites, playback and **My list** with Jellyfin 10.10.x or 10.11.x. Films in **My list** require at least 10.10.2. Beyond 10.11.x, only verified favorites and playback imports are available. Preview shows limits per account.

## How to use it

![Synchronization with Demo Server unchecked and Next disabled until you choose an account](../images/settings/synchronization.webp)

1. Open **Settings**, then **Synchronization**, or **Sources**, then **Manage synchronization**. **Skip for now** leaves sharing unchanged.
2. Select your account and **Jellyfin libraries**. Under **Kaveo folders**, select where you open the same titles locally or on your network. Files stay in place. Choose **Next**.
3. Choose directions. Under **Start syncing**, select **Include existing activity** or **From now on**. The latter leaves existing differences alone.
4. Enable **Sync playback for episodes of matched series**. Use **Match titles or exclude items** to pair shows. Kaveo matches episodes by season and episode number in aired order. Confirm each cut before sharing positions.
5. Choose **Preview changes**. Review every page before **Confirm changes**.
6. **Check consistency** compares without applying changes.

## Good to know

- Films can use a private playlist. **Sync series in My list across Kaveo devices** uses Jellyfin preferences visible only in Kaveo. Preview may initialize empty preferences.
- Wait for metadata and network scans. Hidden titles participate. Server data survives unlinking and vault locking.
- Automatic sync waits for playback to stop. **Pause** stops new requests. Direct Jellyfin playback still reports to that server.
- **Edit** renews consent. Rebuilding preserves pending changes for review.
