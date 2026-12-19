---
title: "PST Backup Conflicts With an Open Outlook: Resolve a Locked or Inconsistent Copy"
description: "A locked or inconsistent PST backup while Outlook is running? Follow these targeted checks to resolve the outlook pst backup conflict and verify a clean copy."
seo_title: "Outlook PST Backup Conflicts With Open Outlook: Fix Locked Copy"
seo_description: "A locked or inconsistent PST backup while Outlook is running? Follow these targeted checks to resolve the outlook pst backup conflict and verify a clean copy."
keywords:
  - "outlook pst backup"
date: 2026-12-19T11:03:57+08:00
publishDate: 2026-12-19T11:03:57+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You started a backup of your local PST archive while classic Outlook was still open, and now the copy is locked or inconsistent, leaving you unsure whether it is safe to use. The conflict is not random: Outlook holds an exclusive lock on the live PST, so any copy taken during that session can be incomplete or unreadable. Before you delete anything, work through these checks in order.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Confirm the lock and the copy state

Close Outlook completely, then wait for the process to exit. Open Task Manager and look for OUTLOOK.EXE; if it remains, end the task. Now inspect the backup file: right-click it, choose Properties, and check the size against the original PST. A backup that is smaller than the source, or that has a timestamp from before Outlook closed, is suspect. Try opening the backup in Outlook via File > Open & Export > Open Outlook Data File. If it opens without a repair prompt and the folder counts match the original, the copy is likely intact.

## Isolate the conflict

If the backup still reports as locked, confirm no sync client, antivirus scan, or indexing service is holding it. Pause those temporarily and retry. For the **outlook pst backup** itself, take a fresh copy only after Outlook has fully exited, using a plain file copy to a different drive. This separates a true file lock from a stale partial copy.

## Verification test

Reopen Outlook and compare the Inbox item count and total folder count in the backup against the live archive. Then send a test message to yourself and confirm it appears in both. If counts diverge, discard the backup and recopy after a clean shutdown.

## Rollback and recovery

Keep the original PST untouched until the backup passes verification. If the backup fails, delete only the copy, never the source. If the source itself prompts for repair, stop and [Ask for help](/#consult) before running any repair tool.
