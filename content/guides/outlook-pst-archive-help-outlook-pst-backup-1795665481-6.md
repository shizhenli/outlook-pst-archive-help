---
title: "PST Backup Conflicts With an Open Outlook: Resolve the Lock Before Diagnosing"
description: "A locked or inconsistent PST backup while classic Outlook is running usually means the file is in use. Check the lock, close Outlook cleanly, and verify the copy before trusting it."
seo_title: "Outlook PST Backup Conflict: Fix a Locked or Inconsistent Copy"
seo_description: "A locked or inconsistent PST backup while classic Outlook is running usually means the file is in use. Check the lock, close Outlook cleanly, and verify the copy before trusting it."
keywords:
  - "outlook pst backup"
date: 2026-12-11T11:03:55+08:00
publishDate: 2026-12-11T11:03:55+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You started an **outlook pst backup** while classic Outlook was still open with your local archive attached, and now the copy is locked or inconsistent and you cannot tell whether it is safe.

## Confirm the lock is from Outlook

First, check whether Outlook actually released the PST. In File Explorer, open the folder holding the archive and look for a small lock overlay on the .pst file. Then open Task Manager and check for any running outlook.exe process. If Outlook is still listed, the file is still held open, and any copy made now can be incomplete. Close Outlook from File > Exit, wait for the process to disappear, then confirm the lock overlay is gone. If the overlay remains after Outlook has fully closed, another program such as a sync client or antivirus scan may be holding the file.

## Make a clean copy and verify it

With Outlook closed and the lock cleared, copy the PST to a different drive rather than the same folder. Compare the file size against the original; a smaller copy signals an interrupted write. Then reopen Outlook and confirm the archive folders and a few recent messages are present. This is your verification test: if the archive opens normally and the copy matches in size, the backup is trustworthy.

## Roll back if the copy looks wrong

If the copied file is smaller or Outlook reports it cannot open, discard that copy and keep the original untouched. Do not run repair tools on the only remaining file. Restore from your previous good backup if one exists, then repeat the copy with Outlook fully closed.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

If the lock persists after Outlook is closed, or the copy stays inconsistent, [ask for help](/#consult) before making further changes.
