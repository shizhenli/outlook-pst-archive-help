---
title: "Outlook PST Repair: ScanPST Errors and How to Read Them"
description: "Diagnose ScanPST errors during Outlook PST repair: read the log, isolate the cause, back up the file, and verify the archive opens before you trust it."
seo_title: "ScanPST Errors: Diagnose Outlook PST Repair Failures Safely"
seo_description: "Diagnose ScanPST errors during Outlook PST repair: read the log, isolate the cause, back up the file, and verify the archive opens before you trust it."
keywords:
  - "outlook pst repair scanpst errors"
date: "2026-11-15T18:48:51+08:00"
publishDate: "2026-11-15T18:48:51+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

Outlook refuses to open an archive and ScanPST returns an error instead of a clean repair. The most common root cause is not a damaged mailbox at all, but a file that ScanPST cannot write to: a locked PST, a read-only attribute, a path on a network share, or a copy that was truncated mid-backup. Treating **outlook pst repair scanpst errors** as a diagnosis problem rather than a repair problem saves you from running a destructive tool against the only copy you have.

## Quick triage: match the signal to the likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| ScanPST stops with "file is in use" or access denied | Outlook still running, or the PST is locked by another process | Task Manager for OUTLOOK.EXE; close and retry |
| ScanPST reports errors but the file size never changes | PST is read-only, or the folder permissions block writes | File properties > Read-only; effective NTFS permissions |
| ScanPST runs to 100% then reports the file cannot be repaired | Structural damage beyond the tool's recovery scope | ScanPST log file; compare against a known-good backup |
| Archive opens but folders are empty after repair | Repair recovered the file container, not the message store | Folder count before and after; check for a `.bak` copy |
| ScanPST errors on a PST stored on a mapped drive or UNC path | Unsupported location for a live PST | Confirm the file is on a local fixed disk |
| Error appears only on a file over 20 GB | Size and format limits (ANSI vs Unicode PST) | File size and format via Outlook account settings |

## Reproduce the failure before you change anything

ScanPST (the Inbox Repair Tool) lives at `C:\Program Files\Microsoft Office\root\Office16\SCANPST.EXE` on current Click-to-Run installs, or under `C:\Program Files (x86)\Microsoft Office\Office16\` on older builds. Locate it with a search rather than assuming the path, because the folder name changes between Office versions.

Before running it, confirm nothing holds the file:

```powershell
# Confirm Outlook is not running
Get-Process OUTLOOK -ErrorAction SilentlyContinue

# Find the PST and check attributes and size
$pst = "C:\Users\<user>\Documents\Outlook Files\archive.pst"
Get-Item -LiteralPath $pst | Select-Object FullName, Length, Attributes, LastWriteTime

# Check for a leftover lock or backup copy
Get-ChildItem -LiteralPath (Split-Path $pst) -Filter "*.pst*" | Select-Object Name, Length, LastWriteTime
```

If `Attributes` includes `ReadOnly`, clear it before scanning. If the file sits on a network share, copy it to a local disk first — ScanPST against a UNC path is a common source of misleading errors.

Run ScanPST interactively, point it at the PST, tick the option to create a backup of the scanned file, and let it finish. Then read the log. It is written to `%LOCALAPPDATA%\Temp\ScanPST.log` on most systems; if it is not there, search `%TEMP%` for `ScanPST*.log`. The log lists the specific structures that failed, which is far more useful than the dialog summary.

For a repeatable check on a copy, run it from a command prompt so you can capture output:

```cmd
cd /d "C:\Program Files\Microsoft Office\root\Office16"
SCANPST.EXE "D:\pst-test\archive-copy.pst"
```

Work on a copy, never the original, until you know what the tool is going to do.

## Safe repair sequence with a verification pass

1. **Close Outlook completely.** Confirm with `Get-Process OUTLOOK` that no process remains. A background instance is the single most frequent cause of a failed scan.
2. **Copy the PST to a local working folder.** Use a copy that preserves the timestamp, and keep the original untouched. If the copy itself fails partway, stop — that points to disk or file-system trouble, not mailbox corruption.
3. **Clear read-only attributes and confirm free disk space.** ScanPST needs room roughly equal to the file size for its backup and repair pass.
4. **Run ScanPST on the copy.** Accept the backup option. If it reports errors, run it a second time on the same copy; a second pass that reports no errors is a normal outcome after a first pass that fixed structures.
5. **Verify before you swap files.** The pass condition is concrete: the repaired copy opens in Outlook without a repair prompt, the folder tree matches what you recorded beforehand, and a sample of recent messages in each major folder opens with attachments intact. If any of those fail, the repair did not succeed regardless of what the dialog said.
6. **Swap in the repaired file only after verification.** Rename the original to `archive.pst.orig`, move the verified copy into place, then reopen Outlook.

**Rollback:** if the repaired file misbehaves, close Outlook, delete or rename the new PST, and restore `archive.pst.orig` plus the `.bak` file ScanPST created. Nothing in this sequence is irreversible as long as you keep the original until verification passes.

## When ScanPST errors mean something else

ScanPST is a structural checker, not a recovery tool. It rebuilds headers and pointers; it does not reconstruct deleted content or repair a file whose data blocks are physically gone. If the log shows repeated failures in the same structure after two passes, or the file size is unchanged and the archive still will not open, further scans will not help.

At that point, check whether the problem is access rather than corruption. A password prompt that blocks the archive is a different failure with a different fix — see [Outlook Archive PST Will Not Open: When the Password Prompt Blocks Access](/guides/outlook-pst-archive-help-outlook-archive-pst-will-not-open-1794659867-2/). If the file is simply too large to open or move, the size limits are the constraint, not the structure: [Outlook PST File Too Large to Open or Move: A Controlled Fix](/guides/outlook-pst-archive-help-outlook-pst-file-too-large-1794645746-3/). And if the archive was produced by a backup or export that ran while Outlook was open, the copy may be inconsistent from the start — [PST Backup Conflicts With an Open Outlook: Diagnose the Lock Before You Copy](/guides/outlook-pst-archive-help-outlook-pst-backup-while-outlook-open-1794659878-5/) covers that path.

If the log points to genuine corruption and you need to recover content rather than just reopen the container, review [Outlook PST Corrupt File Error: Diagnose Before You Repair](/guides/outlook-pst-archive-help-outlook-pst-corrupt-file-error-1794659896-10/) before reaching for any third-party tool. For environments with multiple mailboxes, shared archives, or roaming profiles, the [diagnostic kit](/diagnostic-kit/) collects the checks above into a single run. If you would rather have the sequence reviewed against your setup, you can [request a consultation](/#consult).

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## FAQ

### Why does ScanPST say the file is in use when Outlook is closed?

Another process usually holds the handle: a search indexer, a backup agent, antivirus scanning the PST, or a second Outlook profile running under a different session. Check with `Get-Process OUTLOOK` and, if needed, use Resource Monitor's Disk tab to find the handle on the PST path. Reboot only after you have identified the holder, so the problem does not return.

### Is it safe to run ScanPST twice on the same file?

Yes. A second pass on the same copy is a normal step, and a clean second pass is a reasonable signal that the first pass resolved the structural errors. Always run it on a copy with the backup option enabled, and never run it against the only existing copy of an archive.

### Can ScanPST recover deleted emails or missing folders?

No. ScanPST repairs file structure and pointers. It does not restore deleted messages, and it cannot recreate folders whose data blocks are gone. If folders are missing after a repair, compare the folder tree against your pre-repair notes and treat the archive as partially recovered.

### What should I do if ScanPST reports errors on a PST stored on a network drive?

Copy the file to a local fixed disk and scan the copy. Live PST files on network shares are not a supported configuration and produce errors that do not reflect the file's actual condition. If the copy fails to complete, investigate the share and the network path before scanning again.
