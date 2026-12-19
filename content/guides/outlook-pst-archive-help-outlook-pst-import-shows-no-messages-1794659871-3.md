---
title: "Outlook PST Import Shows No Messages: Empty Import Triage"
description: "Trace why an Outlook PST import finishes with an empty folder tree: check filters, archive scope, file type, and profile state before repairing."
seo_title: "Outlook PST Import Shows No Messages: Empty Import Triage Checklist"
seo_description: "Trace why an Outlook PST import finishes with an empty folder tree: check filters, archive scope, file type, and profile state before repairing."
keywords:
  - "outlook pst import shows no messages"
date: "2026-11-16T08:03:18+08:00"
publishDate: "2026-11-16T08:03:18+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

When an Outlook PST import finishes and the folder tree appears but contains nothing, the most common root cause is that the import ran against the wrong scope: a filter, a date range, or a folder selection that excluded the messages you expected. The second most common cause is that the file was never a PST to begin with, or that the messages were imported into a different profile or data file than the one you are looking at. If **outlook pst import shows no messages**, work through triage, reproduction, and a controlled repair with a verification pass before touching the source file.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Folders appear but every one is empty | Import filter or date range excluded all items | Re-run the wizard and inspect the Filter and date options before clicking Finish |
| No new folders at all after import | File was not a PST, or it was imported into another profile | Check the file extension and the profile that was active during import |
| Only some folders are empty | Source PST had those folders empty, or selection omitted subfolders | Open the source PST directly and compare folder counts |
| Import completes instantly with no progress bar | File is tiny, corrupt, or already attached to the profile | Check file size and whether the PST is already listed under Data Files |
| Messages visible in one view but not another | View filter, grouped view, or search scope hiding items | Switch to a clean view and clear the search box |
| Error or warning during import | Corrupt PST or password-protected archive | Run ScanPST on a copy and confirm the password |

## Confirm what the wizard actually did

The Outlook Import and Export wizard does not always tell you where items went. Before changing anything, confirm the target. Open **File > Info > Account Settings > Account Settings > Data Files** and note every PST listed, its path, and which one is set as default. If the import created a new data file, it may sit below the existing mailbox in the folder pane, collapsed. Expand every top-level node before concluding the import was empty.

Next, check whether the source file is genuinely a PST. A file renamed to `.pst` that is actually an MBOX, EML bundle, or a truncated download will import as an empty container. On Windows, confirm the type in File Explorer with extensions visible, and check the size:

```powershell
# List PST files with size and last write time
Get-ChildItem -Path "C:\Users\<you>\Documents\Outlook Files" -Filter *.pst -Recurse |
  Select-Object FullName, Length, LastWriteTime

# Confirm the file header is a PST (first 4 bytes should be !BDN)
Format-Hex -Path "C:\Users\<you>\Documents\Outlook Files\archive.pst" -Count 4
```

A valid PST begins with the bytes `21 42 44 4E`. If the header differs, the file is not a PST and no import will populate it. If the file is zero bytes or a few kilobytes, the export that produced it likely failed; see [PST Export Completes but Selected Folders Are Missing: A Targeted Fix](/guides/outlook-pst-archive-help-outlook-pst-export-stops-halfway-1794645758-6/) for the export-side checks.

## Reproduce the import with logging visible

Reproduce the problem once, deliberately, so you can see which option drops the items. Close Outlook, then reopen it and run **File > Open & Export > Import/Export > Import from another program or file > Outlook Data File (.pst)**. On the options page, clear **Do not import duplicates** temporarily and leave the filter blank. Watch the progress dialog: an import that jumps from 0 to 100 percent in under a second is processing an empty or unreadable container, not a large archive.

If you need a record of what happened, enable Outlook logging before the run. Logging writes to `%TEMP%\Outlook Logging\` and produces files such as `ImportExport_<date>.log`:

```cmd
setx OUTLOOK_LOG 1
rem Restart Outlook, run the import, then inspect:
explorer "%TEMP%\Outlook Logging"
```

Search the log for the source path, the target store name, and any `MAPI_E_` error codes. A target store name that does not match the data file you inspected is the clearest sign the items landed elsewhere. For a broader look at how the wizard handles filters and folder selection, the companion guide [Outlook PST Import Shows No Emails: A Targeted Fix](/guides/outlook-pst-archive-help-outlook-pst-import-no-emails-1794645742-2/) covers the option-level differences.

## Safe repair sequence

Work on a copy, never the only copy. Close Outlook fully, confirm no `OUTLOOK.EXE` process remains in Task Manager, then copy the PST to a working folder. If the file is large or on a network share, copy locally first; a stalled copy is a separate failure covered in [Outlook PST File Too Large to Open or Move: A Controlled Fix](/guides/outlook-pst-archive-help-outlook-pst-file-too-large-1794645746-3/).

1. Run **ScanPST** (`SCANPST.EXE`, usually in `C:\Program Files\Microsoft Office\root\Office16\`) against the working copy. Let it complete the repair pass and run it a second time if it reports errors.
2. Open the repaired copy directly in Outlook via **File > Open & Export > Open Outlook Data File**. If the folders populate here, the file is sound and the original import options were the problem.
3. Re-run the import into a fresh, empty PST created through **Account Settings > Data Files > Add**. Importing into an empty target removes ambiguity about duplicates and existing folders.
4. If the source is password-protected, confirm the password opens it before importing; a locked archive can present as empty. The password path is covered in [Outlook Archive PST Will Not Open: When the Password Prompt Blocks Access](/guides/outlook-pst-archive-help-outlook-archive-pst-will-not-open-1794659867-2/).

**Verification pass condition:** the new data file shows the expected top-level folders, each folder's item count matches the source when opened directly, and a spot-check of three messages opens with attachments intact. If any of those three checks fail, stop and treat the source as suspect rather than repeating the import.

**Backup and rollback:** before the repair, export the current profile's data files to a dated folder and record the original PST paths. If the repaired import produces duplicates or a broken tree, remove the newly added data file through **Account Settings > Data Files > Remove** (this detaches it without deleting the file), then reattach the original PST. Keep the pre-repair copy until the verification pass succeeds.

## FAQ

### Why does the import finish instantly with no messages?
An instant finish usually means the wizard processed an empty container. Check the file header and size first; a file that is not a PST or is truncated will import as nothing. If the file is valid, the filter or date range on the options page excluded every item.

### The folders imported but the messages did not. What changed?
This points to a filter, a date range, or an import of only the folder structure. Re-run the import with the filter cleared and confirm the source folders actually contain items by opening the PST directly before importing.

### Can importing into an existing PST hide the messages?
Yes. Items can merge into an existing folder, land under a duplicate folder name, or be suppressed by the duplicate-detection option. Import into a new empty PST to get a clean, verifiable result.

### Do I need to repair the PST if the import is empty?
Not always. Repair is warranted when ScanPST reports errors or the file will not open directly. If the file opens and shows messages, the problem is in the import options, not the file.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

If the checks above leave the cause unclear, or the environment involves shared mailboxes, multiple profiles, or network-stored archives, the [diagnostic kit](/diagnostic-kit/) provides a structured collection pass. For hands-on help with a stubborn archive, you can [request a consultation](/#consult).
