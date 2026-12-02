---
title: "PST Backup Locked by Running Outlook: Diagnose Before You Retry"
description: "A backup copy of your local PST is locked or inconsistent while classic Outlook is running. Follow a controlled diagnosis, interpret each check, verify the backup, and recover safely if it fails."
seo_title: "Outlook PST Backup Conflicts With an Open Outlook: Fix the Lock"
seo_description: "A backup copy of your local PST is locked or inconsistent while classic Outlook is running. Follow a controlled diagnosis, interpret each check, verify the backup, and recover safely if it fails."
keywords:
  - "outlook pst backup"
date: 2026-12-02T09:04:02+08:00
publishDate: 2026-12-02T09:04:02+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You started a backup of your local PST archive, but the copy is locked or inconsistent because Outlook is still open, and you need a controlled diagnosis before retrying.

## Confirm the lock source

Close every Outlook window, then open Task Manager and check for any remaining OUTLOOK.EXE process. If it is still listed, the PST is likely held open and your backup will stay locked. If it disappears, the lock came from the running session, not from the file itself.

Next, right-click the PST file, choose Properties, and clear the read-only attribute if it is set. A read-only PST cannot be copied reliably and will produce an inconsistent backup.

## Check the PST state before copying

In Outlook, go to File, Account Settings, Data Files, and note the exact path of the archive. Then close Outlook completely and confirm the process has ended. Copy the PST to a different drive, not the same folder. If the copy completes without an error and the file size matches the original, the lock was session-related. If it fails with a sharing violation, another process still holds the file.

## Verification test

Open the copied PST in Outlook using File, Open & Export, Open Outlook Data File. Browse the folder tree and open a few recent messages. If the folders and items appear, the copy is usable. If Outlook reports the file is in use or damaged, delete the copy and do not overwrite your original.

## Rollback and recovery

Keep the original PST untouched until the copy passes verification. If the copy fails, close Outlook, wait for the process to end, and repeat the copy once. If it still fails, stop and

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult) before making further changes. For a reliable **outlook pst backup**, always copy while Outlook is fully closed and verify the copy before deleting anything.
