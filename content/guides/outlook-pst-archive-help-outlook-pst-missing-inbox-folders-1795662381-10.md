---
title: "Why Your PST Export Skips Inbox Folders (and How to Recover Them)"
description: "PST export finishes but inbox folders are missing? Learn targeted checks for outlook pst missing inbox folders, verify the export, and recover safely."
seo_title: "outlook pst missing inbox folders: Fix Export That Skips Folders"
seo_description: "PST export finishes but inbox folders are missing? Learn targeted checks for outlook pst missing inbox folders, verify the export, and recover safely."
keywords:
  - "outlook pst missing inbox folders"
date: 2026-12-02T11:03:49+08:00
publishDate: 2026-12-02T11:03:49+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You exported your classic Outlook local PST archive, but the new file lacks the inbox folders you selected.

## Confirm What Was Actually Exported

Open the new PST in Outlook via File > Open & Export > Open Outlook Data File. Expand the folder tree. If the Inbox appears but subfolders do not, the export likely ran in a mode that skips subfolders. Check the export dialog: when you choose "Include subfolders," verify the checkbox is ticked for each selected parent. If you exported only the Inbox node without subfolders, the result is expected. Re-run the export with subfolders enabled and note the exact folder count before and after.

## Check the Source PST and Profile

Close Outlook. Locate the source PST and confirm it is not marked read-only. In Outlook, right-click the source root, choose Data File Properties, and check the folder size and item count. If the source Inbox shows zero items or an error, the export will produce empty or missing folders. Run Scanpst.exe on the source PST; if it reports errors, repair a copy first, then export from the repaired copy. Also confirm you are exporting from the correct profile and data file, not a stale one.

## Verification Test

Create a small test folder under Inbox with two messages. Export only that folder with subfolders enabled to a new PST. Open the new PST and confirm the test folder and messages appear. If they do, repeat the full export. If they do not, the source PST or profile is the cause.

## Rollback and Recovery

Before retrying, rename the incomplete export PST to keep it as a reference. Do not delete the source PST. If the source is damaged, work from the repaired copy and keep the original untouched. For persistent **outlook pst missing inbox folders** after these checks,

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult) with your export settings and Scanpst log.
