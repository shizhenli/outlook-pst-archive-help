---
title: "Outlook PST File Too Large: A Step-by-Step Diagnosis Before You Move It"
description: "Stuck because your Outlook PST is too large to open or move? Follow these targeted checks to confirm the size limit, test access, and recover safely."
seo_title: "Outlook PST File Too Large to Open or Move: Diagnose First"
seo_description: "Stuck because your Outlook PST is too large to open or move? Follow these targeted checks to confirm the size limit, test access, and recover safely."
keywords:
  - "outlook pst file too large"
date: 2026-12-01T11:03:55+08:00
publishDate: 2026-12-01T11:03:55+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You're working in classic Outlook with a local PST archive, and now the file won't open or move because it's too large.

## Confirm the actual size and limit

First, close Outlook completely. In File Explorer, navigate to the PST file, right-click it, and choose Properties. Note the exact size in GB. For classic Outlook, the default ANSI PST limit is 2 GB, while Unicode PSTs can go up to 50 GB by default. If the file is at or near those numbers, the size limit is the likely blocker. If it's well below, stop here and check for permissions or corruption instead.

## Test whether Outlook can still read it

Reopen Outlook and try to open the PST via File > Open & Export > Open Outlook Data File. If you get a specific error like "The file is too large" or "Cannot open," that confirms the limit. If it opens but folders are missing, the issue is different. Record the exact message—it tells you whether the file is merely oversized or also damaged.

## Try a safe copy before any move

Do not cut and paste the PST. Instead, copy it to a local drive with enough free space. If the copy fails with a filesystem error, the volume may not support the file size. Check that the destination is NTFS, not FAT32. If the copy succeeds, you now have a rollback point.

## Verification test

After copying, open the copied PST in Outlook. If it opens, the original location or move method was the problem. If it still refuses, the file itself is at the limit and needs splitting or repair.

If these steps don't resolve it,

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult) before deleting or overwriting anything. Keep the original PST untouched until you have a verified working copy—that is your recovery path if a repair or split goes wrong. Remember, an **outlook pst file too large** error is often just a size threshold, not permanent data loss.
