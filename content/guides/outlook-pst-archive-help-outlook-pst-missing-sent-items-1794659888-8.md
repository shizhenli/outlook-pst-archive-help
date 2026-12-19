---
title: "PST Export Finished but Sent Items Is Missing: Diagnose the Folder"
description: "Find out why Sent Items is absent from an exported PST, check the export scope and folder tree, and verify the archive before you delete anything."
seo_title: "Outlook PST Missing Sent Items After Export: Diagnose the Folder"
seo_description: "Find out why Sent Items is absent from an exported PST, check the export scope and folder tree, and verify the archive before you delete anything."
keywords:
  - "outlook pst missing sent items"
date: "2026-11-17T08:06:32+08:00"
publishDate: "2026-11-17T08:06:32+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

An export that reports completion but leaves no Sent Items folder in the resulting PST is almost always a scope problem, not a corruption problem: the folder was excluded by the export selection, filtered by date range, or written to a different PST than the one you opened. Confirm the export scope and the folder tree before you run any repair tool.

When **outlook pst missing sent items** is the symptom, treat it as a verification task first. Open the archive, expand the root, and check whether Sent Items exists but is empty, exists under a different parent, or is absent entirely. Each of those three outcomes points to a different cause and a different fix.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Sent Items folder absent from the archive root | Folder was not selected in the Export Outlook Data File wizard, or the export used a filter that excluded it | Re-run the wizard and inspect the folder checkboxes under the mailbox root |
| Sent Items present but empty | Date range filter ("Only items after" / "before") excluded the messages, or the folder was exported from a different mailbox/profile | Check the filter dates in the wizard and confirm which profile was active |
| Sent Items present with only recent mail | AutoArchive or retention policy moved older sent mail to an Online Archive or a different PST | Compare the archive against the mailbox's Sent Items count and the Online Archive |
| Sent Items appears under a subfolder or a duplicate root | Export included a subfolder tree, or the PST already existed and the export appended to it | Expand every node in the archive and look for a second top-level root |
| Export log shows the folder skipped | Item count exceeded the ANSI PST 2 GB limit or the file hit the configured size cap | Check the PST file size and the export log |
| Sent Items missing only for shared or delegated mailboxes | The export ran against the primary mailbox, not the shared mailbox | Confirm the account selected in the wizard |

## Reproduce the export and read the scope

The fastest way to prove the cause is to repeat the export into a fresh, empty PST and watch what the wizard actually selects. Do not export over the existing archive.

1. In Outlook, choose **File > Open & Export > Import/Export > Export to a file > Outlook Data File (.pst)**.
2. Select the mailbox or account that owns the Sent Items you expect. If the mailbox is shared or delegated, it appears as a separate top-level entry; select that entry, not your own mailbox.
3. Tick **Include subfolders** only if you want the whole tree. If you tick it, confirm Sent Items is checked at the root level.
4. Open **Filter** and check both date fields. A filter set to "Only items after" a date later than your sent mail will produce an empty Sent Items folder with no error.
5. Choose a new file path, for example `C:\Exports\sent-check.pst`, and finish the wizard.

If you need to confirm what the wizard wrote, inspect the file from a command prompt. The file size alone tells you whether anything substantial was written:

```powershell
# Confirm the export file exists and has a plausible size
Get-Item "C:\Exports\sent-check.pst" | Select-Object Name, Length, LastWriteTime

# List PST files in the default Outlook data location
Get-ChildItem "$env:LOCALAPPDATA\Microsoft\Outlook\*.pst" |
  Select-Object Name, Length, LastWriteTime
```

A PST that is a few kilobytes is effectively empty. A PST in the hundreds of megabytes almost certainly contains mail, which means the folder is present but you are looking in the wrong place or under a filter.

For a deeper look at how the export root and subfolder tree are structured, see [Outlook PST Export Missing Folders: Check the Root and Subfolders](/guides/outlook-pst-archive-help/). If the wizard is dropping specific folders rather than the whole tree, the pattern is covered in [PST Export Finishes Without the Expected Folders: Fixing Selected Folder Omissions](/guides/outlook-pst-archive-help-outlook-pst-export-selected-folders-on-1794659892-9/).

## Check the archive tree before assuming data loss

Open the new PST with **File > Open & Export > Open Outlook Data File** and expand every node. Look for these specific conditions:

- **A second top-level root.** When you export into an existing PST, Outlook appends the exported folders under the existing root. You can end up with two "Sent Items" entries at different depths. Search the tree rather than trusting the first node.
- **Sent Items nested under Deleted Items or a custom folder.** This happens when the source mailbox had a non-standard folder structure or a rule moved sent mail.
- **An empty Sent Items with a non-zero item count in the status bar.** If the count shows items but the list is blank, the view filter is hiding them. Switch to **View > Change View > All Mail** and clear **View > View Settings > Filter**.
- **The archive is in the Online Archive, not the local PST.** Sent mail older than the retention policy may live in the Online Archive attached to the mailbox, which the local export does not include.

If the PST will not open at all, or prompts for a password you do not have, stop and work through [Outlook Archive PST Will Not Open: When the Password Prompt Blocks Access](/guides/outlook-pst-archive-help-outlook-archive-pst-will-not-open-1794659867-2/) before continuing.

## Safe repair steps and verification

Work on a copy. Never run a repair tool against the only copy of an archive.

1. **Back up the PST.** Close Outlook, then copy the file to a separate drive or share:

```powershell
Copy-Item "C:\Exports\sent-check.pst" "D:\Backups\sent-check-$(Get-Date -Format yyyyMMdd-HHmm).pst"
```

2. **Re-export with the correct scope.** Use a new file name, select the correct mailbox, tick Sent Items explicitly, and clear the date filter unless you need it.
3. **If the folder is present but unreadable**, run the Inbox Repair Tool against the copy:

```powershell
& "C:\Program Files\Microsoft Office\root\Office16\SCANPST.EXE" "D:\Backups\sent-check.pst"
```

   ScanPST writes a log next to the file. Read it before you accept the repair; a repair that reports errors on the Sent Items node means the source data, not the export, is the problem.
4. **If the export log shows a size cap**, split the export by date range into two or three PSTs rather than forcing one large file. The limits and workarounds are covered in [Outlook PST File Too Large to Open or Move: A Controlled Fix](/guides/outlook-pst-archive-help-outlook-pst-file-too-large-1794645746-3/).

**Verification pass condition:** the new PST opens without a prompt, Sent Items appears exactly once at the mailbox root, the item count matches the source mailbox's Sent Items count (allowing for items outside any date filter you intentionally applied), and a sample of at least five messages opens with attachments intact. If any of those fail, do not delete the source mailbox data.

**Rollback:** close Outlook, delete the new PST, and restore the backup copy to its original path. Because you never modified the source mailbox, rollback is a file operation, not a mailbox restore.

## FAQ

### Why does my exported PST have no Sent Items folder at all?

The folder was not included in the export selection. The Export Outlook Data File wizard only writes folders that are ticked, and the checkbox state is not always obvious when **Include subfolders** is on. Re-run the export into a new file and confirm Sent Items is checked at the root of the correct mailbox.

### Sent Items is in the PST but the messages are gone. What happened?

Check the date filter in the wizard first. A filter set to "Only items after" a date later than your sent mail produces an empty folder with no warning. If no filter was set, confirm you exported the right profile and mailbox, and check whether the messages were moved to the Online Archive by a retention policy.

### Can I merge the missing Sent Items back into the archive?

Yes. Open both PSTs in Outlook, select the messages in the source Sent Items, and drag them into the target Sent Items folder, or use **File > Open & Export > Import/Export > Import from another program or file**. Import into a copy first and verify the count before replacing the original.

### Does ScanPST recover a missing Sent Items folder?

No. ScanPST repairs damaged structures inside a PST; it cannot recreate a folder that was never exported. If the folder is absent, the fix is a correct re-export. Run ScanPST only when the folder exists but its contents will not open.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

If the export behaves differently across multiple mailboxes, profiles, or shared mailboxes, the [diagnostic kit](/diagnostic-kit/) covers the collection steps that make the pattern visible. For environments where the export scope cannot be pinned down, you can [request a consultation](/#consult) and bring the export log and folder tree with you.
