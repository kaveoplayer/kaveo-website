---
title: An SSH server (SFTP)
description: Trust an SSH server by its key, and sign in with a password, a key file or your SSH agent.
order: 31
---

## What it is for

Connect to a server over SSH and check its identity before sending your credentials.

![Verification asks you to check the SSH key fingerprint before pinning it](../images/sources/network-sftp-question.webp)

## How to use it

1. In **Sources**, click **Connect a server**, then **SFTP**. Paste *sftp://nas/~/media* in **Full address** and enter **User name**.
2. Under **Sign in with**, choose **Password**, **Key file** or **SSH agent**. If your key has a passphrase, enter it too.
3. Click **Test**. On the first connection, compare the fingerprint under **Verification** with the one from your server. Only if they match, click **Pin this key**. Kaveo repeats the test.
4. When the test succeeds, click **Next** to [choose folders and review your choices](network-folders.md).

## Good to know

- Leave **Folder on the server** empty for your home folder or enter a path such as */srv/media*.
- If the key changes, Kaveo refuses the connection. Verify the change before clicking **Forget this key** and pinning the new one. You’ll need your password again.
- If the server asks for a second sign-in code, use a key file or the SSH agent.
