---
title: "Outlook PST Backup While Outlook Open: Resolving the Locked or Inconsistent Copy"
description: "Troubleshoot a locked or inconsistent PST backup when Outlook is open. Follow these checks to diagnose and resolve the conflict."
seo_title: "Fix: Outlook PST Backup While Outlook Open Conflicts"
seo_description: "Troubleshoot a locked or inconsistent PST backup when Outlook is open. Follow these checks to diagnose and resolve the conflict."
keywords:
  - "outlook pst backup while outlook open"
date: 2026-12-06T09:04:12+08:00
publishDate: 2026-12-06T09:04:12+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You start a backup of your local PST archive while classic Outlook is still running, and the resulting copy is locked or inconsistent. This is a common conflict between Outlook's file access and your backup tool.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Check the backup tool's file handling

First, confirm whether your backup software uses Volume Shadow Copy (VSS) or a simple file copy. Open the backup log and look for errors like "file in use" or "sharing violation." If present, the tool tried to read the PST without VSS support. Result interpretation: a sharing violation means Outlook holds an exclusive lock, so the backup cannot proceed reliably.

## Verify Outlook's lock state

Close Outlook completely. Then open Task Manager and check for any lingering OUTLOOK.EXE process. If one remains, end it. Now try the backup again. If it succeeds with Outlook closed, the conflict is confirmed. For a safe **outlook pst backup while outlook open**, you need a tool that supports VSS or you must schedule backups when Outlook is closed.

## Run a verification test

After any successful backup, open the copied PST in Outlook using File > Open & Export > Open Outlook Data File. Check that folders and recent items appear. If the copy opens without a repair prompt, it is consistent. If Outlook asks to repair, the backup is incomplete.

## Rollback and recovery note

If your current backup is locked or inconsistent, do not overwrite your original PST. Keep the original file untouched and delete the failed copy. Restore from your last known-good backup if needed. For guided diagnosis of your specific setup, [ask for help](/#consult).
