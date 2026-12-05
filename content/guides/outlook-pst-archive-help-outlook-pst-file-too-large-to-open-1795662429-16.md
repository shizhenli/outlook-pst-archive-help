---
title: "Outlook PST File Too Large to Open: Diagnose and Recover"
description: "Diagnose an Outlook PST file that is too large to open or move. Check size limits, test integrity, and recover access without losing data."
seo_title: "Outlook PST File Too Large to Open: Practical Diagnosis"
seo_description: "Diagnose an Outlook PST file that is too large to open or move. Check size limits, test integrity, and recover access without losing data."
keywords:
  - "outlook pst file too large to open"
date: 2026-12-05T11:03:51+08:00
publishDate: 2026-12-05T11:03:51+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You are trying to open or move a local PST archive in classic Outlook, but Outlook or Windows stops you because the file exceeds a size limit.

## Confirm the actual size and limit

First, locate the PST file outside Outlook. Right-click it, choose Properties, and note the exact size in GB. Compare that number with the configured limit for your Outlook version and PST format. If the file is at or above the limit, the refusal is expected. If it is well below, the error may be misleading and you should test the file before assuming size is the cause.

## Test whether the file is readable

Make a copy of the PST in a separate folder. In Outlook, use File > Open & Export > Open Outlook Data File and select the copy. If Outlook opens it, the original path or profile is the problem. If Outlook refuses the copy too, the file itself is at fault. This separates a size limit from corruption.

## Reduce size safely before moving

If the file opens, archive or delete large items in controlled batches, then compact the PST. If it will not open, do not keep forcing it; repeated attempts can worsen damage. At this point, the **outlook pst file too large to open** condition needs a recovery step rather than another move.

## Verification test

After any repair or compaction, reopen the PST, check that key folders and recent items are present, and confirm the file size is below the limit. Only then attempt the move.

## Rollback note

Keep the untouched original PST until the repaired copy passes the verification test. If the repaired file fails, restore the original and

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult) before making further changes.
