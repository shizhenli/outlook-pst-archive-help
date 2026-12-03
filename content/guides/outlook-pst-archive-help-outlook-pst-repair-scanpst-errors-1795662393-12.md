---
title: "ScanPST Errors Keep Your Archive Closed: A Step-by-Step Repair Check"
description: "Troubleshoot ScanPST errors that leave your archive PST closed. Follow targeted checks, interpret results, verify recovery, and know when to roll back."
seo_title: "Fix ScanPST Errors When Outlook PST Archive Won't Open"
seo_description: "Troubleshoot ScanPST errors that leave your archive PST closed. Follow targeted checks, interpret results, verify recovery, and know when to roll back."
keywords:
  - "outlook pst repair scanpst errors"
date: 2026-12-03T11:03:59+08:00
publishDate: 2026-12-03T11:03:59+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

Your archive PST will not open, and Outlook reports the file is corrupt, leaving you stuck before any controlled diagnosis.

## Confirm the Error and Locate the PST

Close Outlook. In File Explorer, enable hidden items and navigate to `C:\Users\<you>\AppData\Local\Microsoft\Outlook`. Locate the archive file (often `archive.pst`). Right-click it, choose Properties, and confirm the file size is not zero bytes. A zero-byte file cannot be repaired by ScanPST; restore it from backup instead. If the size looks normal, copy the PST to a local folder such as `C:\PST_Test` to rule out network or sync conflicts.

## Run ScanPST and Read the Result

Start ScanPST.exe (typically in `C:\Program Files\Microsoft Office\root\Office16`). Browse to the copied PST and click Start. If the scan reports errors, select Repair. If it reports no errors but Outlook still cannot open the file, the problem is likely profile-related, not file corruption. If ScanPST crashes or reports it cannot read the file, stop and do not overwrite the original. These are the **outlook pst repair scanpst errors** that often mask a deeper file structure issue.

## Verification Test

After repair, open Outlook and try to open the archive via File > Open & Export > Open Outlook Data File. If the archive opens and folders appear, the repair succeeded. If it still fails, do not run ScanPST repeatedly on the same file.

## Rollback and Recovery Note

Before any repair, keep the original PST untouched. If ScanPST fails or the archive remains closed, restore the original file from your backup and seek guided diagnosis.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult) to avoid further damage.
