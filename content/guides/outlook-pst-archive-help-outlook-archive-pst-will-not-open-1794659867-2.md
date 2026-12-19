---
title: "Outlook Archive PST Will Not Open: Password Prompt Blocks Access"
description: "Diagnose why Outlook archive PST files will not open at the password prompt, then repair or roll back safely with a verified backup copy."
seo_title: "Outlook Archive PST Will Not Open: Fix the Password Prompt"
seo_description: "Diagnose why Outlook archive PST files will not open at the password prompt, then repair or roll back safely with a verified backup copy."
keywords:
  - "outlook archive pst will not open"
date: "2026-11-15T18:48:51+08:00"
publishDate: "2026-11-15T18:48:51+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

When **outlook archive pst will not open** and Outlook keeps returning to a password prompt, the most common root cause is a mismatch between the archive's stored password state and the profile entry that references it. Outlook is not asking for a password because the file is corrupt; it is asking because the profile believes the archive is protected, or because the archive was created on a different machine or Outlook version. Treat the prompt as a configuration signal first, and only move to repair tools after you have confirmed the file itself is readable.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Password prompt appears every time the archive is clicked, even with a blank password | Profile entry expects a password the file no longer has | Open Control Panel > Mail > Data Files and check the archive's properties |
| Prompt rejects the password you know is correct | Keyboard layout, Caps Lock, or a stale cached credential | Type the password into Notepad first to confirm characters, then retry |
| Archive is listed but greyed out or shows "Not available" | File path changed, drive letter moved, or network share offline | Confirm the .pst path exists in File Explorer before touching Outlook |
| Prompt appears, then Outlook closes or reports "The file is not a personal folders file" | Header damage or a truncated copy | Run a read-only check with SCANPST before any repair |
| Prompt only appears on a second machine or after a profile rebuild | Archive was attached with a different password policy | Compare the archive's properties on both profiles |

## Confirm the archive is actually the problem

Before changing anything, establish whether Outlook can read the file at all. Close Outlook completely, then locate the archive. The default location for an Outlook archive created by AutoArchive is:

```
%USERPROFILE%\Documents\Outlook Files\archive.pst
```

For older profiles or manually attached archives, check the path shown in File > Info > Account Settings > Account Settings > Data Files tab. Note the exact path and file size. If the file is on a network share or removable drive, copy it to a local folder first; a dropped connection produces the same prompt behavior as a password problem.

Next, run the Inbox Repair Tool in read-only mode against a copy, not the original:

```
"C:\Program Files\Microsoft Office\root\Office16\SCANPST.EXE" "C:\Temp\archive-copy.pst"
```

If SCANPST reports that the file is not a personal folders file or cannot be read, stop here. The problem is file integrity, not the password. See [Outlook PST corrupt file error: diagnose before you repair](/guides/outlook-pst-archive-help-outlook-pst-corrupt-file-error-1794659896-10/) for the next step. If SCANPST opens the file and lists folders, the archive is readable and the prompt is a profile or credential issue.

## Reproduce the prompt under controlled conditions

Reproduction tells you whether the prompt is tied to the profile or to the file. Create a temporary Outlook profile (Control Panel > Mail > Show Profiles > Add) and attach the archive there. If the prompt appears in the new profile too, the archive carries a password flag. If it only appears in the original profile, the profile entry is stale.

Also check the registry entry that stores the archive path for the profile:

```
HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Profiles\<ProfileName>
```

Look under the profile's subkeys for the archive path value. A path pointing to a missing drive or an old machine name will trigger the prompt on every access. Do not edit this key while Outlook is running; close Outlook, export the key first, then compare the path against File Explorer.

## Safe repair steps

Work in this order and stop as soon as the archive opens without a prompt.

1. **Back up the archive.** Copy the .pst to a separate folder and confirm the copy size matches the original. If Outlook is open, close it first; a copy taken while Outlook holds the file can be inconsistent. The guide on [PST backup conflicts with an open Outlook: diagnose the lock before you copy](/guides/outlook-pst-archive-help-outlook-pst-backup-while-outlook-open-1794659878-5/) covers the lock check.
2. **Detach and reattach the archive.** In Account Settings > Data Files, select the archive, choose Remove, then Add it back from its current path. This clears a stale profile entry without touching the file.
3. **Clear the stored password flag.** In the Data Files tab, open the archive's properties and remove any password, then apply. If the option is greyed out, the archive is read-only or on a read-only share; copy it locally and retry.
4. **Repair only if SCANPST flagged errors.** Run SCANPST in repair mode on the copy, then attach the repaired copy and test. Keep the original untouched until the repaired copy opens cleanly.
5. **Rebuild the profile as a last resort.** Create a new profile, attach the archive, and set it as default. This resolves profile-level corruption that survives steps 1 through 4.

## Verification pass condition

The fix is complete when all of the following are true: Outlook opens the archive without a password prompt; the folder tree shows the expected folders and message counts; you can open a message and an attachment from the archive; and a second close-and-reopen of Outlook does not bring the prompt back. If any of these fail, roll back.

## Backup and rollback

Keep the original .pst and the pre-change registry export until verification passes. To roll back, close Outlook, restore the original .pst over the working copy, re-import the registry key, and reopen the original profile. If the archive was attached to a new profile, remove that profile rather than deleting the file. For archives that are large or split across multiple files, review [Outlook PST file too large to open or move: a controlled fix](/guides/outlook-pst-archive-help-outlook-pst-file-too-large-1794645746-3/) before attempting a move, since a partial copy can reintroduce the prompt.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## FAQ

### Why does Outlook ask for a password on an archive I never password-protected?

The profile entry can retain a password flag from an earlier attachment, a different machine, or a policy that was later removed. Detaching and reattaching the archive in Account Settings > Data Files usually clears it. If the prompt persists in a brand-new profile, the flag is stored in the file itself and must be removed through the archive's properties.

### The password prompt accepts my password but the archive still will not open. What now?

That pattern points to file integrity rather than credentials. Run SCANPST in read-only mode on a copy. If it reports errors, repair the copy and attach that; if it cannot read the file at all, the archive is damaged and the password is a symptom, not the cause.

### Can I open the archive without Outlook to confirm it is readable?

Yes. SCANPST opens the file independently of the profile and lists folders when the file is readable. A successful read-only scan is strong evidence that the prompt is a profile or path issue, which is faster to fix than a repair.

### Will removing the password from the archive delete my messages?

No. Removing the password flag changes access control only. Messages, folders, and attachments remain in the file. Still, take a copy first, because any operation on a .pst carries a small risk if the file is already inconsistent.

## When to escalate

If the archive opens in a clean profile but not in the production profile, and a profile rebuild does not hold, the environment likely has policy or add-in interference. The [diagnostic kit](/diagnostic-kit/) covers profile, policy, and add-in checks for complex setups. If you need a second set of eyes on a multi-user or shared archive arrangement, you can [request a consultation](/#consult) with the specifics of your profile and file paths.

For related issues, see [Outlook PST import shows no messages: why the wizard finishes empty](/guides/outlook-pst-archive-help-outlook-pst-import-shows-no-messages-1794659871-3/) when an archive attaches but appears empty.
