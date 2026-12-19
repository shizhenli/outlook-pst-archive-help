---
title: "Outlook PST Export Stops Halfway: Diagnose the Stall and Finish the Archive"
description: "Find out why an Outlook PST export stalls partway through, isolate the cause with log and size checks, then repair and verify the archive safely."
seo_title: "Outlook PST Export Stops Halfway: Diagnose and Resume the Archive"
seo_description: "Find out why an Outlook PST export stalls partway through, isolate the cause with log and size checks, then repair and verify the archive safely."
keywords:
  - "outlook pst export stops halfway"
date: "2026-11-15T18:48:51+08:00"
publishDate: "2026-11-15T18:48:51+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

When an Outlook export appears to stop partway through, the progress bar freezes, the wizard sits at a fixed percentage, or the finished PST holds only the first few folders. The most common root cause is not a crashed wizard but a size or item-count ceiling: the destination PST reaches the 2 GB ANSI limit or the 20 GB default Unicode limit, or the source mailbox contains a single item or folder that Outlook cannot write, and the export halts at that point without a clear error.

If you are searching for **outlook pst export stops halfway**, treat the stall as a boundary problem first. The export is usually working correctly up to the point where a limit, a locked file, or a damaged item blocks the next write. The job is to find which boundary you hit before you change anything.

## Quick triage: match the stall to its likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Progress bar freezes at a fixed percentage and never resumes | Destination PST hit a size or item limit (2 GB ANSI or 20 GB Unicode default) | File size of the target .pst in File Explorer and the format chosen in the wizard |
| Export finishes but later folders are empty or absent | Folder selection or subfolder inclusion missed, or the stall skipped remaining folders | Reopen the wizard and confirm "Include subfolders" and each checked folder |
| Wizard closes with an error mentioning the file or access | Destination PST is open in Outlook, locked by another process, or on a network share | Close Outlook, check for lock files, and export to a local NTFS path |
| Stall occurs at the same item every attempt | A single corrupt message or attachment the exporter cannot read | Run ScanPST on the source, or export that folder separately to isolate the item |
| Export stalls only on very large mailboxes | Source OST/PST approaching its own size ceiling or disk space exhausted | Free space on the destination drive and source store size |

## Reproduce the stall under controlled conditions

Before repairing anything, reproduce the failure so you know exactly where it stops. Work on a copy of the source data where possible, and export to a fresh local folder rather than a network share.

1. Confirm the destination format. In Outlook, go to **File > Open & Export > Import/Export > Export to a file > Outlook Data File (.pst)**. Note whether the wizard offers a format choice; older ANSI stores cap at 2 GB, while Unicode stores default to 20 GB.
2. Watch the progress dialog and record the exact percentage and the folder name shown when it freezes. That folder is your boundary marker.
3. Check the destination file size and free disk space while the export runs. A file that stops growing at roughly 2 GB or 20 GB confirms a size ceiling.
4. Check for locks. Close Outlook and look for `~$` lock files or a `.pst` held open by another process.

On Windows you can confirm the size and lock state from a terminal:

```powershell
# Destination PST size and last write time
Get-Item "D:\Exports\archive.pst" | Select-Object Name, Length, LastWriteTime

# Free space on the destination volume
Get-PSDrive D | Select-Object Used, Free

# Processes holding the file (requires handle.exe from Sysinternals)
handle.exe "D:\Exports\archive.pst"
```

If the export is stalling on a specific folder, export that folder alone to a new PST. If it stalls at the same item, the problem is content, not capacity. If it stalls at the same size regardless of folder, the problem is the destination limit.

## Safe repair steps and a verification pass

Apply one fix at a time and re-run the export after each, so you can attribute the result.

- **Raise or split the destination.** If you hit a size ceiling, export in batches by year or folder into separate PSTs, or create a Unicode PST with a higher limit via the registry value `HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\PST\MaxLargeFileSize` and `WarnLargeFileSize` (DWORD, in MB). Restart Outlook after the change.
- **Fix folder selection.** Re-run the wizard, expand every folder, and confirm "Include subfolders" is checked. Missing folders after a stall often mean the wizard skipped unchecked branches. See [PST Export Finishes Without the Expected Folders: Fixing Selected Folder Omissions](/guides/outlook-pst-archive-help-outlook-pst-export-selected-folders-on-1794659892-9/) for the selection audit.
- **Clear locks.** Close Outlook fully, end any lingering `OUTLOOK.EXE` process, and export to a local path. If a backup or sync tool is holding the file, pause it; the lock behavior is covered in [PST Backup Conflicts With an Open Outlook: Diagnose the Lock Before You Copy](/guides/outlook-pst-archive-help-outlook-pst-backup-while-outlook-open-1794659878-5/).
- **Isolate corrupt content.** Run `SCANPST.EXE` on the source store, then retry. If a single item still blocks the export, move it out of the folder and export again. For repair sequencing, see [Outlook PST Corrupt File Error: Diagnose Before You Repair](/guides/outlook-pst-archive-help-outlook-pst-corrupt-file-error-1794659896-10/).

**Verification pass condition:** the export completes to 100%, the destination PST opens in Outlook, and the folder count and total item count match the source mailbox. Compare the folder tree side by side and spot-check the newest and oldest messages in each folder. Only then consider the export finished.

**Backup and rollback:** before any repair, copy the source PST/OST and the destination PST to a separate drive. If a fix makes things worse, close Outlook, restore the copies, and remove any registry change you made. Keep the pre-repair copy until you have verified the new archive.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## FAQ

### Why does my PST export stop at exactly the same percentage every time?

A repeatable stop point usually means a boundary, not randomness. The destination PST is hitting a size or item limit, or the exporter is reaching a specific corrupt item it cannot write. Check the destination file size at the freeze and export the folder shown in the progress dialog on its own to confirm which it is.

### Can I resume a PST export that stopped halfway?

No. Outlook's export wizard does not resume. The partial PST is still usable for the folders it already wrote, but you must start a new export for the remaining folders. Export the missing folders into a separate PST and keep both, or merge them later.

### Why are folders missing after the export says it completed?

A completed wizard can still skip folders if subfolders were not included or if a stall caused the remaining branches to be dropped. Reopen the wizard, expand the tree, and verify every folder and "Include subfolders" before running it again.

### Does exporting to a network drive cause the stall?

It can. Network shares add locking and latency that Outlook handles poorly during large writes. Export to a local NTFS folder first, then copy the finished PST to the network location once it is verified.

## When the stall needs a deeper look

If you have ruled out size limits, locks, folder selection, and corrupt items and the export still stops, the problem may involve store health, profile damage, or a mixed environment. For complex setups, the [diagnostic kit](/diagnostic-kit/) provides structured checks. If you want a second set of eyes on the archive plan, you can [request a consultation](/#consult) without any obligation.
