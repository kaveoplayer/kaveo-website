---
title: When a network folder can't be reached
description: How Kaveo says that a NAS or shared folder is not answering, and how to read it again.
order: 17
---

## What it is for

Check the status of a shared folder and bring its titles up to date.

![A network folder's card reading Unreachable, its folder not reached, and the reason shown on hover: no file sharing service is listening on that port](../images/sources/network-status-hover.webp)

## How to use it

1. Click **Sources**: each connection's card shows **Online**, **Unreachable**, **Sign-in
   refused** or **Needs your answer**, with the reason on hover.
2. If you see **Choose Retry to scan**, Kaveo cannot verify the server’s identity.
   Choose **Retry** only on a trusted network. **Test** checks the connection.
3. Once the server is back, click **Retry** on the card to read its folders again.

## Good to know

- A category whose network folder can't be reached says so at the top of its page, with **Retry**
  (with **Confirm the server** when its server needs your answer, or **Connect without
  encryption…** for a plain connection you have not accepted yet). The line leaves as soon as the
  folder answers.
- Its titles stay in the library, marked *last seen*, until a scan reads the folder again.
- SMB shares can report changes directly. Kaveo checks other folders such as WebDAV
  about once a minute. Automatic refresh pauses while you play from that connection
  and stays off on metered connections.
- A queued [subtitle translation](../subtitles/translation-queue.md) of one of its episodes waits,
  and says why in the queue, while the folder can't be reached, its connection is metered, or a
  title from it is open in the player.
- A server that refuses a change in one folder stops Kaveo offering changes there for ten minutes;
  **Test** makes it ask again sooner.
