---
title: "PST Export Finishes With No Error but Selected Folders Are Absent"
description: "Diagnose why an Outlook PST export completes but omits selected folders, with triage checks, repair steps, and a verification pass before deleting the source."
seo_title: "PST Export Missing Folders: Why Selected Folders Are Skipped"
seo_description: "Diagnose why an Outlook PST export completes but omits selected folders, with triage checks, repair steps, and a verification pass before deleting the source."
keywords:
  - "outlook pst export selected folders only"
date: "2026-11-17T09:10:31+08:00"
publishDate: "2026-11-17T09:10:31+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

An Outlook export that runs to completion and reports no error, yet leaves out the folders you ticked, is almost always a scope problem rather than a corruption problem. The wizard exported a different set of folders than you intended, because the selection was made at the wrong tree level, the filter excluded the items, or the profile was pointing at a different data file than the one you browsed. Confirm the scope before you touch repair tools.

This guide covers how to reproduce the omission deliberately, isolate whether the cause is selection, filtering, or the source store, then repair the export and verify it before you delete anything. If you want the export to contain **outlook pst export selected folders only** and nothing else, the checks below are the ones that decide it.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Export finishes instantly, file is a few KB | Only the parent folder was ticked, subfolders were not | Reopen the wizard and expand every node under the ticked parent |
| Sent Items or a custom folder absent, Inbox present | Folder excluded by the date range or filter | Check the filter date range against the newest item in the missing folder |
| Folder appears in the tree but is empty in the new PST | Items are in a different store or under a different account | Compare the folder's parent in Folder List view with the account it belongs to |
| Export stops at a fixed percentage or folder | Large item, damaged item, or a folder over the size limit | Check the item count and size of the folder that stalls |
| Export works for one mailbox, fails for another | Permissions or a shared mailbox not fully cached | Confirm the shared mailbox is downloaded, not online-only |
| Missing folders appear after import, not after export | Import scope, not export scope | Open the exported PST directly before importing |

## Reproduce the omission before changing anything

Do not start repairing until you can make the failure happen on demand. A controlled reproduction tells you whether the export is deterministic (scope or filter) or intermittent (item-level damage or a locked store).

1. Open Outlook, then **File > Open & Export > Import/Export > Export to a file > Outlook Data File (.pst)**.
2. Select the mailbox root, tick **Include subfolders**, and note the exact folder count the wizard shows.
3. Export to a fresh path, for example `C:\PSTExport\scope-test.pst`. Never overwrite an existing archive during a test.
4. Repeat the export ticking only one parent folder, with and without **Include subfolders**.
5. Compare the two files. If the single-folder export is complete and the root export is not, the problem is scope. If both omit the same folder, the problem is the folder itself.

You can also inspect the result without opening Outlook. The `scanpst.exe` utility reports folder and item counts, and a read-only listing of the file confirms it was written:

```powershell
# Confirm the export file exists and has a plausible size
Get-Item "C:\PSTExport\scope-test.pst" | Select-Object Name, Length, LastWriteTime

# Locate the inbox repair tool for the installed Office build
Get-ChildItem "C:\Program Files\Microsoft Office" -Recurse -Filter scanpst.exe -ErrorAction SilentlyContinue |
  Select-Object -ExpandProperty FullName

# Run a scan (read-only pass first; log is written beside the PST)
& "C:\Program Files\Microsoft Office\root\Office16\scanpst.exe" "C:\PSTExport\scope-test.pst"
```

The scan log is written to the same folder as the PST, named after the file. A clean log with no repair actions means the file structure is sound and the omission is a selection issue. Repair actions on a folder you did not select point to item-level damage in the source store.

## Isolate selection, filter, and source store

### Selection scope

The most common cause is a ticked parent with unticked children. In the export dialog, a ticked folder does not automatically include its subfolders unless **Include subfolders** is enabled, and even then a manually unticked child stays excluded. Expand every node under the folder you care about and confirm each checkbox. For a walkthrough of root versus subfolder behaviour, see [Outlook PST Export Missing Folders: Check the Root and Subfolders](/guides/outlook-pst-archive-help/).

### Filter scope

The export filter has a date range and an item-type filter. A folder whose items all fall outside the range exports as an empty folder, which looks identical to an omitted folder. Open the missing folder in Outlook, sort by Received or Modified, and note the oldest and newest dates. Set the filter range wider than that span, and clear any item-type restriction unless you deliberately want to exclude attachments or meeting requests.

### Source store

If the folder is in a shared mailbox, an archive, or a second data file, the export runs against the store you selected at the top of the wizard, not the folder you can see in the tree. Switch to **Folder List** view, expand the account, and confirm which data file owns the folder. A folder under an online-only shared mailbox may not be fully cached, so the export skips items it cannot read. Right-click the shared mailbox and choose **Download all folders** or the equivalent sync option, wait for the status bar to show it is up to date, then export again.

If the export stalls at a fixed point rather than finishing, the cause is usually a single oversized or damaged item. That pattern is covered in [PST Export Completes but Selected Folders Are Missing: A Targeted Fix](/guides/outlook-pst-archive-help-outlook-pst-export-stops-halfway-1794645758-6/).

## Safe repair and verification

Work in this order. Each step is reversible, and none of them modifies the source mailbox.

1. **Back up the source store.** Close Outlook, then copy the source PST to a separate drive. If the store is locked by a running Outlook, follow [PST Backup Conflicts With an Open Outlook: A Controlled Fix](/guides/outlook-pst-archive-help-outlook-pst-backup-1794645750-4/) rather than forcing the copy.
2. **Repair the source if the scan flagged errors.** Run `scanpst.exe` against the source PST, not the export, and let it create its backup file. Do not delete the backup until verification passes.
3. **Re-run the export with explicit scope.** Tick the root, enable **Include subfolders**, widen the date filter, and write to a new path.
4. **Verify the export directly.** Open the new PST in Outlook via **File > Open & Export > Open Outlook Data File**, expand every folder, and compare item counts against the source. Check the missing folder specifically, not just the total.
5. **Pass condition:** every selected folder is present in the new PST, each contains the expected item count within the filter range, and the scan log for the export shows no repair actions. Only then delete the source backup.

If verification fails, roll back by discarding the new PST and restoring the source from the backup copy. Because the source was never modified, rollback is a file copy, not a restore operation.

## FAQ

### Why does the export finish with no error but leave out a folder I ticked?

Because the wizard reports completion of the scope it accepted, not the scope you intended. A ticked parent without **Include subfolders**, a date filter that excludes every item in that folder, or a folder belonging to a different data file all produce a clean finish with a missing folder.

### Can I export only selected folders and skip everything else?

Yes. Tick only the folders you want, leave **Include subfolders** off unless you need the children, and set the filter range to match the items you want. The resulting PST contains only the ticked folders; the rest of the mailbox is not written.

### The folder is present in the new PST but empty. What does that mean?

The folder structure was exported but no items matched the filter, or the items were not cached locally. Check the date range first, then confirm the folder's store is fully downloaded before exporting again.

### Do I need to repair the PST before exporting selected folders?

Only if `scanpst.exe` reports errors on the source. A clean scan means the omission is scope or filter related, and repair will not change the result. Repairing a healthy file adds risk without benefit.

## When to escalate

If the omission persists after scope, filter, and store checks, and the scan log shows repeated repair actions on the same folder, the store has item-level damage that a simple export will not resolve. For multi-mailbox or shared-store environments, the [diagnostic kit](/diagnostic-kit/) provides the collection steps to capture before escalation. If you need a second opinion on a store you cannot safely test, you can [request a consultation](/#consult) with the folder counts and scan log in hand.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")
