---
title: An S3 bucket
description: Add a folder of an S3 storage bucket with an access key, and what Kaveo writes there.
order: 32
---

## What it is for

Use an access key to connect to a bucket on your own server or at an S3 provider.

![Verification shows the S3 test results and the operations available in the bucket](../images/sources/network-s3-test.webp)

## How to use it

1. In **Sources**, click **Connect a server**, then **S3**. Fill in **Server**, **Bucket** and **Region**. Leave **Folder in the bucket** empty for the whole bucket.
2. Enter the **Access key ID** and **Secret key**. For a temporary key, enter the **Session token** and **Expires (UTC)** too.
3. Keep **Bucket name in the path (most servers; off for AWS)** on unless your provider is AWS.
4. Click **Test**. Under **Verification**, check **What this server allows** to see which writes are available.
5. Click **Next** to [choose folders and review your choices](network-folders.md).

## Good to know

- The test writes and removes a small file before you confirm the connection. If the key cannot list the bucket, Kaveo writes nothing.
- Renaming a file copies it on the server. A film can take minutes.
- Check your computer’s clock if the server refuses the connection.
