---
title: "Outlook PST Missing Folders After Export: Check the Root and Subfolders"
description: "Trace why an exported PST opens without its folder tree: check the export root, subfolder depth, and view filters, then repair and verify safely."
seo_title: "Outlook PST Missing Folders: Verify Export Root and Subfolders"
seo_description: "Trace why an exported PST opens without its folder tree: check the export root, subfolder depth, and view filters, then repair and verify safely."
keywords:
  - "outlook pst missing folders"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

An export that finishes cleanly but opens with an empty or partial folder tree is usually a scope problem, not a corruption problem: the wizard wrote only the folder you selected, so its subfolders were never included. Before you run any repair tool, confirm what was actually written into the PST and where the missing items should have landed.

If you are seeing **outlook pst missing folders** after an export or archive operation, treat it as a verification task first. Most cases resolve by re-running the export from the correct root and confirming the folder tree in a second profile.

## Quick triage: match the symptom to the likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| PST opens with only one folder, no children | Export ran with a single folder selected instead of its parent | Re-open the export wizard and read the folder checkbox state |
| Inbox present, Sent Items and custom folders absent | Subfolders excluded by selection or by a filter applied at export time | Compare the source mailbox tree against the PST tree side by side |
| PST opens empty in one profile, populated in another | Wrong data file attached, or the PST is not the active delivery store | File > Account Settings > Data Files, check the file path |
| Folders visible in the folder pane but show no items | View filter, grouped view, or an active search scope hiding messages | Reset the view and clear the search box |
| Export stops partway with an error dialog | Size limit, damaged source folder, or a locked file | Check the PST size and the Application event log |
| Folders appear under a duplicate root name | The PST was imported into an existing store rather than opened as its own file | Open the PST via File > Open & Export > Open Outlook Data File |

## Confirm what the export actually wrote

The fastest way to separate a scope mistake from a data problem is to inspect the PST in isolation. Do not judge the export from inside the mailbox you exported from, because the folder pane there shows the live mailbox, not the archive.

1. Close Outlook.
2. Locate the PST. The default export location is `C:\Users\<user>\Documents\Outlook Files\`, but the wizard lets the user pick anywhere, so search if needed:

```powershell
Get-ChildItem -Path C:\Users -Recurse -Filter *.pst -ErrorAction SilentlyContinue |
  Select-Object FullName, Length, LastWriteTime |
  Sort-Object LastWriteTime -Descending
```

3. Reopen Outlook, then use **File > Open & Export > Open Outlook Data File** and select the PST. It appears as a separate store at the bottom of the folder pane.
4. Expand the store fully. If the tree stops at the root with no children, the export scope was the root only.
5. Right-click the store root and choose **Data File Properties > Folder Size** to see whether items exist at all. A non-zero size with an empty tree points to a view or filter issue; a near-zero size points to an export scope issue.

If the export was meant to capture a whole mailbox, the correct selection is the mailbox root (the account name), not Inbox. Selecting Inbox exports Inbox only. This is the single most common cause of a partial tree, and it is covered in more detail in [PST Export Finishes Without the Expected Folders: Fixing Selected Folder Omissions](/guides/outlook-pst-archive-help-outlook-pst-export-selected-folders-on-1794659892-9/).

## Rule out view filters and search scope

A folder that exists but looks empty is a different problem from a folder that was never exported. Check these before touching the file:

- Clear the search box at the top of the message list; an active search hides everything outside its scope.
- Use **View > Reset View** on the affected folder.
- Check **View > View Settings > Filter** for a date or category filter left over from earlier work.
- Switch to **View > Change View > IMAP Messages** or **Compact** to rule out a grouped or threaded view collapsing items.
- Confirm the folder is not set to show only unread items via **View > View Settings > Filter > More Choices**.

If items reappear after a view reset, the export was fine and the problem was presentation. Do not re-export.

## Check for a size limit or an interrupted write

When the export stops partway or the PST opens but truncates, the cause is usually the file itself. Legacy ANSI PST files cap at 2 GB, and Unicode PST files have a configurable limit that defaults to 50 GB in current builds. A truncated export often leaves a file that opens but shows only the folders written before the stop.

Check the file size against the limit, then look for the failure in the event log:

```powershell
Get-WinEvent -LogName Application -MaxEvents 200 |
  Where-Object { $_.ProviderName -match 'Outlook|MAPI' } |
  Select-Object TimeCreated, Id, LevelDisplayName, Message |
  Format-List
```

A logged error at the moment the export stopped is stronger evidence than a guess. If the file is at or near the limit, split the export by date range or by folder group rather than retrying the same job. The constraints and workarounds are set out in [Outlook PST File Too Large to Open or Move: A Controlled Fix](/guides/outlook-pst-archive-help-outlook-pst-file-too-large-1794645746-3/).

If the export completed but a specific well-known folder such as Sent Items is absent while others are present, the cause is usually a selection or naming mismatch rather than size; see [PST Export Finishes Without the Expected Folders: Diagnosing a Missing Sent Items Folder](/guides/outlook-pst-archive-help-outlook-pst-missing-sent-items-1794659888-8/).

## Safe repair sequence

Work in this order and stop as soon as the tree is correct. Each step is reversible.

1. **Copy the PST first.** Close Outlook, then copy the file to a backup folder with a dated name. Never run a repair tool on the only copy.
2. **Re-run the export with the correct root.** Select the mailbox root, tick **Include subfolders**, and export to a new file name so the original is preserved.
3. **Open the new PST in a clean profile.** Create a temporary Outlook profile via **Control Panel > Mail > Show Profiles > Add** and attach only the new PST. This removes any chance that a cached view or add-in is masking folders.
4. **Repair only if the tree is still wrong.** Run the Inbox Repair Tool against the copy:

```cmd
"C:\Program Files\Microsoft Office\root\Office16\SCANPST.EXE" "D:\Backup\archive-copy.pst"
```

Accept the backup file the tool offers, let it complete, then reopen the copy. If the tool reports errors it cannot fix, do not keep retrying; the file needs a different recovery path.

5. **Verify the pass condition.** The repair is complete when the PST opens in the clean profile, the folder tree matches the source mailbox folder for folder, and **Folder Size** reports non-zero totals for the folders that should contain mail. Anything short of a full tree match means the job is not finished.

**Rollback:** if the repaired copy behaves worse than the original, delete the temporary profile, discard the repaired file, and restore the dated backup copy. Because the original was never modified, rollback is a file copy, not a recovery operation.

## FAQ

### Why does my exported PST show only the Inbox?

Because the export wizard was run with Inbox selected rather than the mailbox root. The wizard exports exactly the checked folders and their children only when the parent is checked. Re-run the export from the account root with **Include subfolders** enabled.

### The folders are there but every one of them is empty. What now?

Check the view filter and the search box first, then confirm the PST size under **Data File Properties > Folder Size**. A populated file with an empty-looking tree is a display problem; a near-empty file means the export captured structure without content, usually because a date filter was applied in the wizard.

### Can I merge a partial PST into a complete one?

Yes, by opening both files and dragging folders between stores, but do it on copies. Importing into an existing store can create duplicate root folders and make the tree harder to read. Verify the merged result in a clean profile before deleting either source.

### Does a missing folder mean the PST is corrupt?

Usually not. Corruption produces open failures, prompt loops, or errors during scan, not a tidy tree with absent branches. If the file will not open at all, work through [Outlook Archive PST Will Not Open: When the Password Prompt Blocks Access](/guides/outlook-pst-archive-help-outlook-archive-pst-will-not-open-1794659867-2/) before assuming damage.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## When to escalate

If the export is correct in a clean profile but fails in the user's normal profile, the remaining variables are add-ins, cached views, and profile-level data file attachments. Disable add-ins under **File > Options > Add-ins > COM Add-ins** and retest. For environments with multiple profiles, shared mailboxes, or delegated access, the [diagnostic kit](/diagnostic-kit/) collects the profile, add-in, and event log state in one pass so the comparison is not guesswork. If the mailbox itself is the source of the problem rather than the export, a short scoped review is available via [consultation](/#consult).
