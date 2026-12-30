---
title: Jellyfin
description: Connect a Jellyfin server and keep your progress in sync.
order: 20
---

## What it is for

Play films, series and [music](../watching/listen-to-music.md) from [Jellyfin](https://jellyfin.org/). Offline progress syncs after reconnecting.

![A connected server on the Sources page: Demo Server with the JELLYFIN badge, a green dot beside its address, chips counting its titles and libraries, and Edit, Reconnect and Remove](../images/sources/jellyfin-connected-card.webp)

## How to use it

### Connect a server

![The connect wizard's connection step: the Name and Server URL fields, the Quick Connect and Username & password choice, and Back, Cancel and Start Quick Connect](../images/sources/jellyfin-connect-form.webp)

1. Click **Sources**, then **Connect a server** and **Jellyfin**.
2. Select a server or fill in **Server URL**.
3. Choose **Quick Connect**, click **Start Quick Connect**, and enter the code in your Jellyfin
   dashboard — or **Username & password** and **Connect**.
4. For each library, choose **New category**, an existing category or
   **Don't import**.
5. Click **Done**.

### Edit a connection

1. Choose **Edit** in **Sources**. Change **Name** or **Server URL**. Sign in again after changing addresses.
2. Select **Sign in again or switch accounts** to change credentials. Confirm any account switch.
3. Choose **Save and review libraries**, then **Done**. If offered, review [synchronization](../settings/synchronization.md).

### When a server stops working

![A server card whose server is silent: a red dot beside its address, the No answer chip, and Edit, Reconnect and Remove](../images/sources/jellyfin-no-answer.webp)

![A server card whose sign-in no longer works: a red dot beside its address, the Credentials refused chip, and Edit, Reconnect and Remove](../images/sources/jellyfin-credentials-refused.webp)

1. Check **Sources**. With *No answer*, only titles with verified [local copies](network-downloads.md) stay visible.
   *Credentials refused* hides all titles from that server until you sign in again.
2. Click **Reconnect** and sign in if asked. New address? See [When a server moves](server-moved.md).

![The reconnect dialog once the server has answered: its address, The saved credentials still work., and under Libraries a row for Films and one for Shows, each saying which category it is in, with Done](../images/sources/jellyfin-reconnect-libraries.webp)

## Good to know

- Prefer HTTPS. Kaveo warns when signing in over HTTP outside this computer.
- In **Sources**, choose **Remove** (trash icon).
  Removing a server or switching accounts offers to delete local copies.
  **Cancel** keeps them hidden from other accounts.
  For later removal, open **Settings › Library › Network cache** and choose **Review downloads from removed Jellyfin accounts**.
- Without a password store, use **Reconnect** after restarting.
