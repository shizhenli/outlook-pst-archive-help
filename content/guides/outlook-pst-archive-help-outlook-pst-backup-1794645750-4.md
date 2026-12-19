---
title: "PST Backup Fails or Copies Inconsistently While Outlook Is Open"
description: "Diagnose why a PST backup fails or produces inconsistent copies while Outlook is open, then repair the lock, copy safely, and verify the archive."
seo_title: "PST Backup While Outlook Is Open: Lock, Copy, and Verify"
seo_description: "Diagnose why a PST backup fails or produces inconsistent copies while Outlook is open, then repair the lock, copy safely, and verify the archive."
keywords:
  - "outlook pst backup"
date: "2026-11-14T19:29:30+08:00"
publishDate: "2026-11-14T19:29:30+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

A PST backup that fails, throws a sharing violation, or produces a copy that will not open is almost always a file-lock problem: Outlook holds `outlook.pst` (and any open archive PST) with an exclusive lock for the whole session. The copy tool sees the file, tries to read it, and either errors out or captures a half-written state. The fix is not a better copy command; it is controlling when and how the file is read.

This guide covers the **outlook pst backup** failure specifically: the lock, the copy, and the verification pass that tells you whether the copy is actually usable.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Copy fails with "being used by another process" or error 32 | Outlook process holds an exclusive lock on the PST | Task Manager for `OUTLOOK.EXE`; check for a hidden or background instance |
| Copy succeeds but the backup PST will not open or prompts for repair | File was read mid-write; header and page state are inconsistent | Compare file size and timestamp against the live PST; run a read-only scan on the copy |
| Backup is smaller than the source PST | Copy ran during compaction, or a sync/OST cache was mistaken for the PST | Confirm the source path; check whether the file is `.pst` or `.ost` |
| Backup works on one machine, fails on another | Roaming profile, cached PST path, or antivirus scanner holding a handle | Check the actual data file path in Account Settings; check AV exclusions |
| Intermittent failures at a fixed time | Scheduled task overlaps with Outlook startup or Send/Receive | Task Scheduler history and Outlook startup time |

## Confirm the lock before you change anything

Do not start by closing Outlook. First prove what is holding the file, because the answer changes the repair.

1. In Outlook, go to **File > Account Settings > Account Settings > Data Files**. Note the full path of every PST listed. A backup of the wrong file is the most common silent failure.
2. Open an elevated Command Prompt and check for running instances:

```bat
tasklist /fi "imagename eq outlook.exe"
```

More than one line means a background or orphaned instance. Also check for the search indexer and any sync client touching the same folder.

3. Identify the process holding the handle. On Windows, Sysinternals Handle works without installing anything:

```bat
handle.exe -a "C:\Users\jsmith\AppData\Local\Microsoft\Outlook\archive.pst"
```

Expect `OUTLOOK.EXE` plus possibly `SearchProtocolHost.exe`. If a third-party backup agent appears, that agent is your conflict, not Outlook.

4. Check the file's last-write time and size, then compare after a failed copy:

```powershell
Get-Item "C:\Users\jsmith\AppData\Local\Microsoft\Outlook\archive.pst" |
  Select-Object FullName, Length, LastWriteTime
```

If `LastWriteTime` moves during your copy window, Outlook is actively writing and any copy taken then is suspect.

5. For a reproducible test, close Outlook fully, confirm `tasklist` returns no `OUTLOOK.EXE`, then run the same copy. If it succeeds cleanly, the lock is confirmed as the cause and you can move to repair. If it still fails with Outlook closed, the problem is permissions, disk space, or antivirus, and the lock path below will not help.

If the copy fails even with Outlook closed, or the PST itself will not open afterward, treat it as a corruption question and follow the diagnosis order in [Outlook PST corrupt file error: diagnose before you repair](/guides/outlook-pst-archive-help-outlook-pst-corrupt-file-error-1794659896-10/) before running any repair tool.

## Safe repair: control the window, then copy

The reliable pattern is a quiesced copy: Outlook closed, no writer active, copy taken, copy verified. Volume Shadow Copy is the alternative when Outlook cannot be closed.

### Option A: quiesced copy (preferred)

1. Ask users to close Outlook. Confirm with `tasklist` that no `OUTLOOK.EXE` remains, including background instances started by add-ins.
2. Wait for any Send/Receive to finish and for the file's `LastWriteTime` to stop changing for at least 60 seconds.
3. Copy with a tool that reports errors rather than skipping them. `robocopy` is the practical choice:

```bat
robocopy "C:\Users\jsmith\AppData\Local\Microsoft\Outlook" "D:\PST-Backups\2024-06-14" *.pst /COPY:DAT /R:2 /W:5 /LOG:"D:\PST-Backups\copy.log" /TEE
```

Check the log for a nonzero exit code. Robocopy exit codes 0–7 indicate success with varying levels of change; 8 and above mean failures occurred.

4. Record the source size and hash, then hash the copy:

```powershell
Get-FileHash "D:\PST-Backups\2024-06-14\archive.pst" -Algorithm SHA256
```

Matching hashes confirm a byte-identical copy. A mismatch means the source changed during the copy; discard and repeat.

### Option B: shadow copy when Outlook must stay open

Use `vssadmin` or a backup product that creates a volume shadow copy, then copy the PST out of the shadow snapshot rather than the live volume. This avoids the lock because the snapshot is read-only. Do not copy the live file with `/B` or raw-read flags and call it a backup; those flags bypass some sharing checks but do not guarantee a consistent database image.

### Verification pass condition

The backup is only good when all of the following are true:

- The copy's SHA256 hash matches the source hash taken in the same quiesced window.
- The copy opens in Outlook without a repair prompt, or a read-only scan with `scanpst.exe` reports no errors.
- Folder count and total item count in the copy match the source, checked via **File > Open & Export > Open Outlook Data File** on a test profile.

If the copy opens but folders or messages are missing, that is a different failure mode; see [PST export finishes without the expected folders](/guides/outlook-pst-archive-help-outlook-pst-export-selected-folders-on-1794659892-9/) for the folder-selection causes.

### Rollback

Keep the previous verified backup until the new one passes verification. If the new copy fails the hash or scan check, delete it, restore the prior backup to the working path, and re-run the quiesced copy. Never overwrite the only known-good copy in place; write to a dated folder and rotate after verification.

## When the lock is not the whole story

Some environments add writers you did not expect: mobile device sync clients, third-party archivers, or endpoint agents that scan PST files on write. If `handle.exe` shows a process other than Outlook, exclude the PST folder from that agent's real-time scan and retest. If the PST is large enough that compaction runs during your backup window, the file will change mid-copy no matter how you schedule it; the size and compaction behavior are covered in [Outlook PST file too large to open or move](/guides/outlook-pst-archive-help-outlook-pst-file-too-large-1794645746-3/).

For multi-machine rollouts where the PST path, profile, and backup agent all vary, the [diagnostic kit](/diagnostic-kit/) collects the handle, hash, and path data in one pass so you are not repeating these checks per user. If you need help designing a backup window around a specific environment, you can [request a consultation](/#consult).

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## FAQ

### Why does my PST backup fail only when Outlook is open?

Outlook opens the PST with an exclusive lock and keeps it for the session. Any copy tool that requests shared read access is denied, which surfaces as a sharing violation or error 32. Closing Outlook releases the lock; a volume shadow copy is the alternative when it must stay open.

### Is copying a PST while Outlook is open ever safe?

Not reliably. The copy may succeed at the filesystem level while capturing a file mid-write, leaving an inconsistent header or page state. The copy can appear to open and then fail a scan or lose recent items. Treat any copy taken with Outlook open as unverified until it passes a hash and scan check.

### How do I verify a PST backup is actually usable?

Compare the SHA256 hash of the copy against the source taken in the same closed-Outlook window, then open the copy in a test profile and confirm folder and item counts. A read-only `scanpst.exe` pass on the copy is a fast secondary check.

### Can I back up an OST file the same way?

No. An OST is a local cache tied to the mailbox and is not a portable archive. Back up the server-side mailbox or export to a PST first, then back up that PST using the quiesced method above.
