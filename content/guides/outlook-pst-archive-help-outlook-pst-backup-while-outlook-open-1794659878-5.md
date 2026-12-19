---
title: "PST Backup Fails While Outlook Is Open: Diagnose the File Lock First"
description: "Diagnose why a PST copy fails or produces an inconsistent file while Outlook is open, then repair safely and verify the backup before you rely on it."
seo_title: "PST Backup While Outlook Open: Diagnose the Lock First"
seo_description: "Diagnose why a PST copy fails or produces an inconsistent file while Outlook is open, then repair safely and verify the backup before you rely on it."
keywords:
  - "outlook pst backup while outlook open"
date: "2026-11-16T10:03:18+08:00"
publishDate: "2026-11-16T10:03:18+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

A backup job that reports "file in use," copies a PST at half its expected size, or finishes with a file Outlook later refuses to mount is almost always a sharing-violation problem, not a disk problem. If you need to run an **outlook pst backup while outlook open**, the first thing to establish is which process holds the exclusive handle on the file. Outlook keeps a read/write lock on any PST it has open, so a copy tool that requests read access is denied outright or, worse, reads a partially flushed page cache.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Backup log shows "being used by another process" or error 32 | Outlook (or a search indexer, antivirus scanner) holds an exclusive handle | `openfiles /query` or Resource Monitor handle search for the `.pst` path |
| Copy succeeds but the PST is smaller than the source or fails to open later | File was read mid-write; pages not yet flushed to disk | Compare byte size and timestamp; run `scanpst.exe` on the copy only |
| Backup works on some days, fails on others | Scheduled task overlaps with Outlook being open, or with a send/receive cycle | Check Task Scheduler start time against Outlook usage and send/receive interval |
| Copy succeeds, but the archive opens with missing recent mail | Snapshot taken before Outlook flushed the change journal | Verify the newest message date in the copy against the live mailbox |
| Error 33 (lock violation) only on network shares | SMB opportunistic locking or a second workstation has the PST open | Check `net session` on the file server and any mapped-drive Outlook profiles |

## Find the process that actually holds the PST

Before changing anything, confirm which process owns the handle. Outlook is the usual suspect, but Windows Search (`SearchIndexer.exe`), third-party antivirus real-time scanners, and OneDrive or Dropbox sync clients also open PST files.

Run an elevated Command Prompt and query open files:

```cmd
openfiles /query /fo table | findstr /i ".pst"
```

If `openfiles` is not enabled, turn on the system maintain-object list first:

```cmd
openfiles /local on
```

That setting requires a reboot. For a faster, non-invasive check, open Resource Monitor (`resmon.exe`), go to the **CPU** tab, expand **Associated Handles**, and type the PST filename into the search box. The owning process appears in the Image column.

To confirm the exact path Outlook is using, check the profile registry key:

```
HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Profiles\<ProfileName>
```

Look at the `001f0320` style value names under the profile, or read the account list in **File > Account Settings > Account Settings > Data Files**, which shows the full path for every open PST. If the PST lives on a network share, also check for a second machine with the same profile mounted.

## Reproduce the failure deliberately

A controlled reproduction tells you whether the lock is the whole story or whether the PST is already damaged.

1. Close Outlook completely and confirm `OUTLOOK.EXE` is gone from Task Manager.
2. Copy the PST to a test folder and record its exact byte size.
3. Reopen Outlook, wait for send/receive to finish, then move one message into the PST.
4. Attempt the same copy again with the same tool and credentials.
5. Compare the result: a hard error means an exclusive lock; a silent success with a smaller or older file means the copy read stale data.

If the copy fails even with Outlook closed, the problem is not the lock. Check permissions on the destination, free space, and whether the PST exceeds the size your copy tool or file system handles comfortably. Very large archives need a different approach entirely, as covered in [Outlook PST file too large to open or move: a controlled fix](/guides/outlook-pst-archive-help-outlook-pst-file-too-large-1794645746-3/).

## Safe repair steps and the verification pass condition

Decide between two supported paths.

**Path A — close Outlook and copy.** This is the cleanest option when you control the schedule. Exit Outlook, confirm no `OUTLOOK.EXE` process remains, then copy with a tool that reports errors rather than skipping files:

```powershell
$src = "C:\Users\<user>\Documents\Outlook Files\archive.pst"
$dst = "D:\Backups\archive-$(Get-Date -Format yyyyMMdd-HHmm).pst"
Copy-Item -LiteralPath $src -Destination $dst -ErrorAction Stop
(Get-Item $src).Length -eq (Get-Item $dst).Length
```

The final line returns `True` only when both files are byte-identical in size. That is your pass condition for a file-level copy: equal length, no error, and a destination timestamp later than the source.

**Path B — export from inside Outlook.** If Outlook cannot be closed during the backup window, use **File > Open & Export > Import/Export > Export to a file > Outlook Data File (.pst)**. This produces a consistent snapshot because Outlook itself reads the store. Note that the wizard's folder selection is easy to get wrong; if the result is missing folders, see [PST export finishes without the expected folders: fixing selected folder omissions](/guides/outlook-pst-archive-help-outlook-pst-export-selected-folders-on-1794659892-9/).

**Verification pass condition.** Do not accept the backup until you can open the copy in Outlook, expand the folder tree, and confirm the newest message date matches the live mailbox within your expected send/receive interval. Then run `scanpst.exe` against the copy — not the original — from `C:\Program Files\Microsoft Office\root\Office16\` (or the `Office15` equivalent). A scan that reports no errors and a folder tree that matches the source is the pass condition.

**Rollback.** Keep the previous good backup until the new one passes verification. If the copy fails verification, delete it, restore the prior backup, and re-run the job with Outlook closed. Never overwrite the only known-good copy in place; write to a timestamped filename and rotate afterwards.

## FAQ

### Can I back up a PST while Outlook is open using Volume Shadow Copy?

A VSS snapshot can capture the file, but Outlook's PST is not transactionally consistent across an arbitrary snapshot point. The snapshot may open, yet contain a stale or partially flushed state. Treat a VSS copy as a fallback, verify it with `scanpst.exe`, and prefer closing Outlook or exporting from within it.

### Why does the copy succeed but the PST is smaller than the original?

Outlook buffers writes and flushes lazily. A copy tool that reads the file while Outlook holds it can capture the on-disk state before recent changes are committed. The size difference and an older newest-message date are the tell. Re-copy with Outlook closed and compare byte length.

### Does closing Outlook always release the PST lock?

Not always. `SearchIndexer.exe`, antivirus scanners, and cloud sync clients can hold handles briefly after Outlook exits. Wait for the process to disappear from Resource Monitor's Associated Handles before starting the copy, or pause the scanner for the backup window.

### Is it safe to copy a PST stored on a network share?

It is possible but fragile. SMB locking, opportunistic locks, and a second workstation with the same profile can all cause error 33. Copy to a local disk first, verify, then move the verified file to the share.

## Compliance and next steps

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

If the copy opens but prompts for a password or refuses to mount, the problem has moved past locking; work through [Outlook Archive PST will not open: when the password prompt blocks access](/guides/outlook-pst-archive-help-outlook-archive-pst-will-not-open-1794659867-2/). If the copy opens but reports structural damage, stop and diagnose before running any repair tool, as described in [Outlook PST corrupt file error: diagnose before you repair](/guides/outlook-pst-archive-help-outlook-pst-corrupt-file-error-1794659896-10/).

For environments with multiple profiles, shared mailboxes, or scheduled jobs across several machines, the [diagnostic kit](/diagnostic-kit/) collects handle, profile, and log data in one pass so you are not guessing which process holds the lock. If you need help mapping the backup window to your actual Outlook usage, you can [request a consultation](/#consult).
