---
title: An S3 bucket
description: Add a folder of an S3 storage bucket with an access key, and what Kaveo writes there.
order: 32
---

## What it is for

Add a bucket of an S3 storage service — your own server or a provider's — as a
[network folder](network-folders.md).

## How to use it

![The Add a network folder dialog for an S3 bucket: Server 127.0.0.1, Port 9000, Bucket kaveo, Region us-east-1, Bucket name in the path on, the access key ID and its secret typed, and after Test It works with What this server allows: Everything Kaveo writes is offered](../images/sources/network-s3-test.webp)

1. In **Add a network folder**, pick **S3**, then fill in **Server**, **Bucket** and **Region**.
   Leave **Folder in the bucket** empty for the whole bucket.
2. Type the **Access key ID** and the **Secret key**. For a temporary key, also type its **Session
   token** and when it **Expires (UTC)**.
3. Keep **Bucket name in the path (most servers; off for AWS)** on, unless your provider is AWS.
4. Click **Test**. Under **What this server allows** it says which writes Kaveo offers in this
   bucket, and why any is not offered.

## Good to know

- To find out what the server checks, the Test writes a small file of its own in the folder and
  removes it. If the key may not list the bucket, Kaveo writes nothing.
- S3 cannot rename: a rename copies the file on the server, so a film can take minutes.
- A connection is not metered unless you turn **Metered** on.
- If the clock of this computer is wrong, the server refuses Kaveo: set the date and time.
