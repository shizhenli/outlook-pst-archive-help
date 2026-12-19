---
title: "Outlook PST File Too Large to Open or Move: A Controlled Fix"
description: "Diagnose why an Outlook PST file is too large to open or move, reduce it safely, and verify the result before you delete any backup."
seo_title: "Outlook PST File Too Large: Diagnose, Shrink, and Verify Safely"
seo_description: "Diagnose why an Outlook PST file is too large to open or move, reduce it safely, and verify the result before you delete any backup."
keywords:
  - "outlook pst file too large"
date: "2026-11-14T19:29:30+08:00"
publishDate: "2026-11-14T19:29:30+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

An **outlook pst file too large** problem usually shows up as a refusal to open the store, a move or copy that fails partway, or a send/receive error naming the file. In most cases the file has crossed the 50 GB default limit for Unicode-format PSTs, or it sits on a volume or network share that cannot accept a file of that size. The fix is a controlled sequence: confirm the real size and format, reduce the store from inside Outlook, then verify before removing anything.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| "The file ... is not a personal folders file" or the store will not open at all | PST at or beyond the 50 GB Unicode ceiling, or a damaged header | File size in Explorer, then `SCANPST.EXE` |
| Copy or move to another drive fails with "not enough disk space" or "file too large" | Destination volume formatted FAT32 (4 GB file limit) or genuinely full | Destination file system and free space |
| Outlook opens but Send/Receive reports errors and the store stops growing | Store near the configured maximum size in the account settings | Account Settings > Data Files > Settings |
| Move to a network share stalls or corrupts the archive | PST accessed over SMB; unsupported and slow for large files | Whether the PST path starts with `\\` |
| Outlook is slow, search returns partial results, and the file keeps growing | Oversized single folders plus deleted items never purged | Folder sizes via Folder Properties |

## Establish the facts before touching the file

Close Outlook first. A PST in use is locked, and any size reading or copy taken while Outlook runs is unreliable. Then confirm three things: the exact byte size, the file format, and where the file lives.

```powershell
# Exact size and location of every PST on the machine
Get-ChildItem -Path "$env:USERPROFILE\Documents\Outlook Files","$env:LOCALAPPDATA\Microsoft\Outlook" `
  -Filter *.pst -Recurse -ErrorAction SilentlyContinue |
  Select-Object FullName, @{n='SizeGB';e={[math]::Round($_.Length/1GB,2)}}, LastWriteTime |
  Sort-Object SizeGB -Descending | Format-Table -AutoSize

# Confirm the destination volume can hold the file
Get-Volume -DriveLetter D | Select-Object DriveLetter, FileSystem, SizeRemaining
```

A PST above roughly 50 GB in a Unicode profile is at the documented ceiling. Files between 1.5 GB and 2 GB in an old ANSI-format profile hit the older 2 GB limit instead. If the destination reports `FAT32`, the 4 GB per-file limit explains a failed move regardless of free space; reformat or choose an NTFS volume.

Next, open Outlook and read the configured limit: **File > Account Settings > Account Settings > Data Files**, select the store, click **Settings**, and check the size figures. Compare that against the file on disk. If Outlook reports a much smaller size than Explorer, the store has uncommitted or orphaned content and needs a repair pass rather than a trim.

If the store will not open at all, run the inbox repair tool against a copy, not the original:

```
"C:\Program Files\Microsoft Office\root\Office16\SCANPST.EXE"
```

Point it at a copy of the PST, let it run, and read the log it writes beside the file (`<name>.log`). A repair that reports errors it cannot fix means the archive needs recovery tooling, not resizing. For a store that fails to open with an error rather than a size warning, work through [Outlook PST Corrupt File Error: Diagnose Before You Repair](/guides/outlook-pst-archive-help-outlook-pst-corrupt-file-error-1794659896-10/) before attempting any reduction.

## Reduce the store from inside Outlook

Shrinking the file is done in Outlook, not in Explorer. Deleting a message does not reduce the PST until the deleted items are purged and the store is compacted.

1. Empty **Deleted Items** and the **Junk Email** folder, then right-click each folder and choose **Delete All** where offered.
2. Check for a large **Sync Issues** folder under the store root; those logs are safe to clear.
3. Right-click the store root, choose **Data File Properties > Folder Size**, and sort by size to find the folders driving growth.
4. Archive or move older mail out of the largest folders into a separate PST, keeping each new archive under a few gigabytes.
5. Run compaction: **File > Info > Account Settings > Account Settings > Data Files > Settings > Compact Now**. Compaction needs free disk space roughly equal to the PST size, so clear space on that drive first.

If you are moving content out rather than deleting it, export to a new PST and confirm the folders arrived intact. A wizard that finishes with missing folders is a separate fault covered in [PST Export Finishes Without the Expected Folders: Fixing Selected Folder Omissions](/guides/outlook-pst-archive-help-outlook-pst-export-selected-folders-on-1794659892-9/).

## Verification pass condition

Do not delete the original until all of these hold:

- The PST opens in Outlook with no error dialog and no repair prompt.
- **Folder Size** totals for the store match what you expect after archiving.
- A test search returns results from the oldest and newest mail in the store.
- A test send and receive completes without a size error.
- Explorer shows the file size has actually dropped, and the file is not still growing after Outlook closes.

If any check fails, stop and restore rather than compacting again.

## Backup and rollback

Before compaction, copy the PST to a separate physical drive while Outlook is closed. A copy taken with Outlook open can be locked or inconsistent; the locking behaviour is explained in [PST Backup Conflicts With an Open Outlook: Diagnose the Lock Before You Copy](/guides/outlook-pst-archive-help-outlook-pst-backup-while-outlook-open-1794659878-5/).

Keep the copy until the verification pass completes. To roll back, close Outlook, rename the compacted file to `store-old.pst`, copy the backup into the original path with the original name, and reopen Outlook. If the profile points at a different path after the move, correct it under **Account Settings > Data Files** rather than editing the registry.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## FAQ

### Can I just split a PST file with a file-splitting utility?
No. Splitting the bytes breaks the internal structure and produces a file Outlook cannot open. Reduce the store by archiving folders in Outlook and compacting, or export subsets to new PSTs.

### Why does the copy fail when the destination drive has plenty of free space?
Check the destination file system. FAT32 caps a single file at 4 GB, so a 30 GB PST will fail there no matter how much space remains. Use an NTFS volume.

### Is it safe to keep a PST on a network share to avoid local disk limits?
No. Outlook does not support PSTs over SMB, and large files on a share are prone to stalls and corruption. Keep the store local and move archives by copying while Outlook is closed.

### The store opens but stops receiving new mail. What now?
That is the configured size limit, not corruption. Archive older folders, compact, and confirm the size figure in Data Files settings drops below the limit.

## When to escalate

If the store will not open even after a repair pass on a copy, or the profile references multiple PSTs across drives, stop and gather the size readings, the SCANPST log, and the exact error text. The [diagnostic kit](/diagnostic-kit/) covers the collection steps for multi-store environments, and you can [request a review](/#consult) with those files attached if the cause is still unclear.
