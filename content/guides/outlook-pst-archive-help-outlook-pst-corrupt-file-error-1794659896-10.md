---
title: "Outlook PST Corrupt File Error: Diagnose the Damage Before Repair"
description: "Trace an Outlook PST corrupt file error to its real cause, reproduce it safely, repair with a verified backup, and confirm the file passes a clear check."
seo_title: "Outlook PST Corrupt File Error: Diagnose Before Repair"
seo_description: "Trace an Outlook PST corrupt file error to its real cause, reproduce it safely, repair with a verified backup, and confirm the file passes a clear check."
keywords:
  - "outlook pst corrupt file error"
date: "2026-11-17T10:03:19+08:00"
publishDate: "2026-11-17T10:03:19+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

Outlook reports that the file is not a personal folders file, or the PST will not open at all, and the usual cause is a damaged header, a truncated write, or a copy taken while Outlook still held the file. Before running any repair tool, confirm which of those you are dealing with, because each one needs a different fix and a blind repair can make the file harder to recover.

This guide treats an **outlook pst corrupt file error** as a diagnostic problem first. You will identify the failure class, reproduce it in a controlled way, repair only after a verified backup, and then confirm the result against a pass condition you can actually check.

## Quick triage: match the signal to the likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| "The file is not a personal folders file" on open | Header or first 512 bytes damaged, or file truncated | File size and last-modified time in File Explorer |
| Error appears only after a crash, power loss, or full disk | Incomplete write to the PST | Free space on the drive and Event Viewer application log |
| Error appears after copying or restoring a backup | Copy taken while Outlook was open, or copy interrupted | Whether the source PST was still mounted during the copy |
| Scanpst finds errors but the file still will not open | Damage beyond the header, or repair ran on the wrong file | Confirm the exact path Scanpst reported |
| File opens but folders or messages are missing | Index damage rather than total corruption | Folder count and item count before and after repair |
| Error on a network share or synced folder | Latency, lock contention, or sync conflict | Move the PST to a local NTFS path and retest |

## Reproduce the failure before you change anything

Reproduction separates a real file problem from a profile or permissions problem. Close Outlook completely, then confirm no process is holding the file.

```powershell
# Confirm Outlook is not running
Get-Process outlook -ErrorAction SilentlyContinue

# Locate PST files and record size plus timestamp
Get-ChildItem -Path "$env:USERPROFILE\Documents\Outlook Files" -Filter *.pst -Recurse |
  Select-Object FullName, Length, LastWriteTime

# Check free space on the drive holding the PST
Get-PSDrive -PSProvider FileSystem | Select-Object Name, Used, Free
```

If the file size is zero, or far smaller than the last known size, treat it as truncated rather than corrupt and stop here. A truncated PST cannot be repaired in place; recover it from a backup instead.

Next, open the file in isolation. In Outlook, go to **File > Open & Export > Open Outlook Data File**, select the PST, and note the exact error text. If it opens cleanly here but fails in the normal profile, the problem is the profile, not the file. If it fails in both places, the file itself is damaged.

For a deeper check, run the Inbox Repair Tool in scan-only mode first. The default path is:

```
C:\Program Files\Microsoft Office\root\Office16\SCANPST.EXE
C:\Program Files (x86)\Microsoft Office\root\Office16\SCANPST.EXE
```

Start Scanpst, browse to the PST, and choose **Start** without selecting **Repair**. Read the log it writes to the same folder as the PST, named after the file with a `.log` extension. The log lists the specific structures it could not read, which tells you whether the damage is in the header, the folder tree, or individual message blocks.

If the file lives on a network share or a cloud-synced folder, copy it to a local path such as `C:\PSTTest\` and repeat the open test there. Sync clients and SMB latency cause errors that look identical to corruption. For files that are simply too large to open, the behavior differs and is covered in [Outlook PST File Too Large to Open or Move: A Controlled Fix](/guides/outlook-pst-archive-help-outlook-pst-file-too-large-1794645746-3/).

## Back up and roll back before any repair

Scanpst modifies the file in place. That is why the backup comes first, not after.

1. Close Outlook and confirm no `outlook.exe` process remains.
2. Copy the PST to a separate drive or folder, not the same directory. Name it with a date, for example `archive-2025-01-14.pst`.
3. Record the original file size and timestamp in a text note alongside the copy.
4. Verify the copy opens in Outlook before you touch the original. If the copy fails too, the damage predates the copy and you need an older backup.

Rollback is a file swap: close Outlook, delete or rename the repaired PST, restore the dated copy to the original path, and reopen. Keep the failed repaired file until you have confirmed the restored copy works, in case you need to compare logs.

If your backup was taken while Outlook was open, the copy may already be inconsistent. The lock behavior and how to avoid it are described in [PST Backup Conflicts With an Open Outlook: Diagnose the Lock Before You Copy](/guides/outlook-pst-archive-help-outlook-pst-backup-while-outlook-open-1794659878-5/).

## Run the repair and confirm a pass condition

With a verified backup in place, run Scanpst again and select **Repair**. Let it complete without interrupting it, then read the log a second time. A successful repair log reports that errors were found and corrected, and it should not list new unreadable blocks.

Your pass condition is three checks, all of which must hold:

- The PST opens through **File > Open & Export > Open Outlook Data File** without an error dialog.
- The folder tree matches the pre-failure structure, including subfolders under Inbox and Sent Items.
- Item counts in the largest folders are at or near the counts you recorded before the failure.

If the file opens but folders are missing, the repair fixed the header and left index damage. That is a different problem from a file that will not open, and the recovery path is covered in [Outlook PST Import Shows No Messages: Why the Wizard Finishes Empty](/guides/outlook-pst-archive-help-outlook-pst-import-shows-no-messages-1794659871-3/).

If Scanpst reports errors it cannot correct, or the file still fails the open check after two repair passes, stop repeating the repair. Each pass writes to the file, and repeated attempts on a badly damaged PST reduce what can be recovered. At that point, work from the backup and consider extracting messages with a dedicated recovery tool into a new PST.

## FAQ

### Can Scanpst fix a PST that reports "not a personal folders file"?

Sometimes, but only when the damage is confined to the header and the rest of the file is intact. If the file size is zero or drastically reduced, the data is gone and Scanpst has nothing to rebuild. Check the size first, then decide.

### Is it safe to run Scanpst more than once on the same file?

One scan-only pass and one repair pass are reasonable. Beyond that, repeated repairs on the same damaged file can strip additional structures. If the second repair does not produce a file that passes the open check, switch to recovery from backup.

### Why does the PST open on one computer but fail on another?

That points to the environment rather than the file: a different Outlook version, a missing permission on the folder, or a network path that the second machine cannot reach reliably. Copy the PST to a local drive on the failing machine and retest before assuming corruption.

### Does moving the PST to a local drive fix the error permanently?

It removes the network and sync variables, which is often enough. It does not repair existing damage. Move the file, test it, and only then decide whether a repair pass is needed.

## When the environment is the problem

Single-file checks cover most cases. When several users report the same PST error, or the failure returns after every repair, the cause is usually shared storage, a sync client, or a profile configuration issue rather than the file. The [diagnostic kit](/diagnostic-kit/) covers collection steps for those multi-machine situations, and you can [request a consultation](/#consult) if you want a second read on the logs before you commit to a recovery path.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")
