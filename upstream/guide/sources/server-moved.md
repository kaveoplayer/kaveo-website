---
title: When a server moves
description: Give Kaveo a server's new address without losing its categories.
order: 25
---

## What it is for

A server whose address changes — a new router, a new IP — stops answering at the old one. Kaveo
keeps the categories that the server supplied.

![Reconnect for Demo Server: the Server URL field with the address Kaveo has, the sentence saying nothing answers there, the hint to type the new address above, and Try again beside Cancel](../images/sources/server-moved-reconnect.webp)

## How to use it

1. Click **Sources** in the top bar. The server's card says *No answer*.
2. Click **Reconnect**. Kaveo tries the old address and says nothing answers there.
3. Type the new address in **Server URL** and click **Try again**. Check the address
   before signing in again. Kaveo keeps the old sign-in tied to the old address.

You can also use **Connect a server**. Sign in to the same account on the same server to keep
your categories. The address alone cannot identify your library.

## Good to know

- An address with no scheme and no port gets Jellyfin's usual ones: *10.0.0.5* becomes
  *http://10.0.0.5:8096*.
- If Kaveo suggests another address, selecting it fills **Server URL**. Check the address before
  retrying or signing in. Prefer HTTPS if you see a warning about sending credentials in cleartext.
- If both addresses lead to the same server and account, Kaveo combines the entries and tells
  you which address it kept. Different accounts stay separate.
- If you return to an older Kaveo version, you may need to sign in again.
- *Checking…* on a card means Kaveo is still asking the server; a large library can take a minute.
