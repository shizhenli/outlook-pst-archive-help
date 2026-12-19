---
title: "Outlook PST Import Shows No Emails: Find the Empty Import Cause"
description: "Diagnose why an Outlook PST import finishes with no emails: check filter settings, folder mapping, and file integrity, then verify and roll back safely."
seo_title: "Outlook PST Import No Emails: Trace the Empty Import Root Cause"
seo_description: "Diagnose why an Outlook PST import finishes with no emails: check filter settings, folder mapping, and file integrity, then verify and roll back safely."
keywords:
  - "outlook pst import no emails"
date: "2026-11-14T19:29:30+08:00"
publishDate: "2026-11-14T19:29:30+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

When **outlook pst import no emails** is the result you see, the wizard has usually finished without error and left the mailbox unchanged. That pattern points to a scope problem rather than data loss: Outlook imported exactly what the filter, folder selection, or target location allowed. Before you touch the file, confirm what the import actually did.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Wizard completes, target folder stays empty | Import filter set to a date range or "Only items" that excludes the mail | Re-run the wizard and read the Filter step before clicking Finish |
| Some folders appear, others do not | Subfolders not selected, or items mapped into an unexpected root | Expand the folder tree in the Import dialog and check the target |
| Import finishes instantly with no progress bar | PST is empty, truncated, or a stub left by a failed copy | Check file size and run a read-only scan with SCANPST.EXE |
| Messages land in a new "Imported Folders" tree | Target set to a new Outlook Data File instead of the existing mailbox | Look under the archive file node in the Folder Pane |
| Duplicate or missing items after import | Prior partial import already moved the same range | Compare item counts per folder before importing again |
| Import fails silently on a network path | PST on a UNC share or synced folder, locked or partially cached | Copy the PST to a local NTFS path and retry |

## Reproduce the import and read the wizard steps

The fastest way to find the cause is to run the import again and stop at each step instead of clicking through. In classic Outlook, go to **File > Open & Export > Import/Export > Import from another program or file > Outlook Data File (.pst)**. In new Outlook, PST import is not supported; use classic Outlook on Windows for this work.

At the file selection step, note the exact path. At the options step, the default is **Do not import duplicates**. If a previous attempt already imported part of the file, this setting will silently skip those items and the result looks empty. Choose **Replace duplicates with items imported** only when you intend to overwrite, and never on a mailbox you have not backed up.

At the folder selection step, expand every node. A collapsed root with no checkbox ticked imports nothing. Confirm the target radio button: **Import items into the same folder in** followed by the correct mailbox, not a newly created data file.

If the wizard offers a Filter button, open it. A date range, a "Only items with" condition, or an unset category filter will exclude everything outside the range. Clear the filter and re-run.

## Check the PST before blaming Outlook

A PST that was copied while Outlook was open, or copied from a network share, can be structurally valid but empty. Confirm the file first:

```powershell
# Confirm size and last write time
Get-Item "C:\Archive\mailbox.pst" | Select-Object FullName, Length, LastWriteTime

# Read-only integrity scan (does not modify the file)
& "C:\Program Files\Microsoft Office\root\Office16\SCANPST.EXE" "C:\Archive\mailbox.pst"
```

SCANPST writes a log to `%LOCALAPPDATA%\Microsoft\Outlook\` named after the PST. Read the summary lines: if it reports zero folders or zero items, the file is empty and no import setting will help. If it reports errors, repair on a copy, not the original.

Also check whether the PST is a stub. A file of a few kilobytes with a recent timestamp usually means the copy was interrupted. Re-copy from the source with Outlook closed. If the source is on a share, copy locally first; Outlook does not reliably read PSTs over UNC paths.

## Safe repair sequence

1. Close Outlook completely. Confirm no `OUTLOOK.EXE` process remains in Task Manager.
2. Copy the PST to a local folder such as `C:\PST-Work\` and keep the original untouched.
3. Run SCANPST on the copy. If it repairs, note the backup file it creates (`.bak`) alongside the PST.
4. Open the copy in Outlook via **File > Open & Export > Open Outlook Data File** and inspect the folder tree directly, without importing. If the folders and counts look right here, the file is fine and the problem is the import scope.
5. Re-run the import with the filter cleared, all folders ticked, and the target set to the existing mailbox.

**Verification pass condition:** after the import, the target folder's item count matches the count you saw when the PST was opened directly, and a spot-check of three folders shows the expected date range and senders. If counts differ, stop and compare before importing again.

**Rollback:** before any import, export the target mailbox folder to a PST via **File > Open & Export > Export to a file**. If the import produces duplicates or wrong placement, delete the imported items by sorting on the Received date or by restoring the pre-import export. Keep the `.bak` file from SCANPST until verification passes.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## FAQ

### Why does the import wizard finish but no emails appear?
Because the wizard imported nothing that matched its scope. The usual causes are an active filter, no folders ticked in the tree, or a target set to a new data file you have not expanded in the Folder Pane. Re-run the wizard and read each step instead of accepting defaults.

### Where do imported emails go if not into my inbox?
Check the Folder Pane for a new Outlook Data File node, often labeled with the PST filename, and for an "Imported Folders" tree. Items imported into a new file are not visible under your mailbox until you expand that node.

### Can I import a PST that SCANPST reports as empty?
No. An empty PST contains no messages to import. Recover the file from the original source, or check whether the copy was interrupted. If the source is gone, treat the file as lost and restore from backup.

### Does new Outlook support PST import?
New Outlook for Windows does not import PST files. Use classic Outlook on Windows to import, then let the mailbox sync. If you need the archive accessible in new Outlook, import into the mailbox rather than a separate file.

## When the import still comes up empty

If the file opens correctly in Outlook but the import still yields nothing, the problem is in the wizard scope or the profile, not the PST. Related guides cover [why the wizard finishes empty](/guides/outlook-pst-archive-help-outlook-pst-import-shows-no-messages-1794659871-3/) and [PST export that omits selected folders](/guides/outlook-pst-archive-help-outlook-pst-export-selected-folders-on-1794659892-9/), which often share the same root cause. For locked or inconsistent copies, see [PST backup conflicts with an open Outlook](/guides/outlook-pst-archive-help-outlook-pst-backup-1794645750-4/).

For multi-profile environments, shared mailboxes, or PSTs on network storage, the [diagnostic kit](/diagnostic-kit/) collects the file, profile, and log details needed to narrow it down. If you have already verified the file and the scope and the import still fails, [request a consult](/#consult) with the SCANPST log and the wizard settings you used.
