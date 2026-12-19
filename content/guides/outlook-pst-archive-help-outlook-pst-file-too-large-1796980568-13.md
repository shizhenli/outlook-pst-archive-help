---
title: "Outlook PST File Too Large: Diagnose and Resolve the Size Limit Before Moving or Opening"
description: "Is your Outlook PST file too large to open or move? Follow these targeted checks to diagnose the size limit and restore access safely."
seo_title: "Outlook PST File Too Large: Fix Open or Move Errors"
seo_description: "Is your Outlook PST file too large to open or move? Follow these targeted checks to diagnose the size limit and restore access safely."
keywords:
  - "outlook pst file too large"
date: 2026-12-19T09:04:20+08:00
publishDate: 2026-12-19T09:04:20+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You're working with a classic Outlook local PST archive, and now Outlook or Windows refuses to open or move it because the file has exceeded a size limit.

## Confirm the actual PST size and format

First, locate the PST file (usually in `C:\Users\<name>\Documents\Outlook Files` or a custom archive path). Right-click it and choose Properties. Check the size in GB. Then, in Outlook, go to File > Account Settings > Data Files, select the PST, and click Open File Location to confirm you're looking at the right file. If the size is near or above 50 GB for a Unicode PST (or 2 GB for an older ANSI PST), the limit is the likely cause. Note the format: ANSI PSTs cap at 2 GB and cannot be enlarged; Unicode PSTs have a configurable limit (default 50 GB).

## Interpret the result correctly

If the file is ANSI and near 2 GB, you cannot move or open it until you reduce its size or convert it. If it's Unicode and near 50 GB, you can raise the limit via the registry (MaxLargeFileSize and WarnLargeFileSize) but only after backing up. If the file is smaller than these thresholds, the error may be permissions or corruption, not size.

## Verification test

After any adjustment, create a new test PST and try to move a small folder into it. Then attempt to open the original PST in Outlook. If it opens and you can move items, the size issue is resolved. If the error persists, the PST may be corrupt.

## Rollback and recovery

Before editing the registry or moving the PST, copy it to another drive. If Outlook fails to open the PST after changes, restore the backup and consider splitting the archive into smaller PSTs. For a guided diagnosis, [Ask for help](/#consult).

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

If you've confirmed the **outlook pst file too large** condition, address the format and limit first, then verify with a test move.
