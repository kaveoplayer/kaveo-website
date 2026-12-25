---
title: A network connection's options
description: Make a network connection read-only, or tell Kaveo its traffic costs money.
order: 29
---

## What it is for

Two switches on a network connection: **Read-only** keeps Kaveo from changing anything on the
server, and **Metered** keeps it from reading files you did not ask for.

## How to use it

1. Click **Sources**, then **Edit** on the connection's card.
2. Turn on **Read-only**, **Metered**, or both, and click **Save**. No **Test** is needed.

![The connection's Edit form with its Options: Read-only and Metered both turned on, each with its sentence, above Save](../images/sources/network-options-form.webp)

## Good to know

- With **Read-only** on, Kaveo writes, renames and deletes nothing there. A change already under way
  finishes first. A refused action says **You set this connection read-only: turn it off with Edit
  on its card in Sources**.

  ![A series card's menu with Delete folder turned off and, under it, the sentence naming the read-only switch](../images/sources/network-options-refused.webp)
- With **Metered** on, Kaveo still lists the folders, but covers and tags wait until you click
  **Read tags** on the card. What you play is read as usual.
- To assign more folders, click **Add folders**. Existing links appear under **Already linked**. Review the additions before confirming. Changing the server address requires a new **Test**.
- A new connection starts with both off.
