---
title: "PST Password Prompt Repeats: Regain Access to Your Archive"
description: "Stuck at the PST password prompt in classic Outlook? Follow these checks to diagnose a forgotten or looping password and restore access to your archive."
seo_title: "Outlook PST Password Protected: Fix the Repeating Prompt"
seo_description: "Stuck at the PST password prompt in classic Outlook? Follow these checks to diagnose a forgotten or looping password and restore access to your archive."
keywords:
  - "outlook pst password protected"
date: 2026-12-06T11:03:54+08:00
publishDate: 2026-12-06T11:03:54+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You open your PST archive in classic Outlook, and the password prompt appears—but the password you enter is rejected, or the same prompt keeps returning, blocking access before you can diagnose further.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Confirm the prompt type and file state
First, note whether the prompt says the password is incorrect or simply reappears after you click OK. An incorrect-password message means Outlook is reading the PST but rejecting your entry. A repeating prompt often means the PST is marked read-only, is stored on a network path, or Outlook is reopening it after a failed attempt. Check the file's properties in File Explorer: if Read-only is ticked, clear it and retry. Also confirm the PST is on a local drive, not a synced or network folder.

## Test with a copy and a new profile
Close Outlook completely. Copy the PST to a local folder and try opening the copy through File > Open & Export > Open Outlook Data File. If the copy opens without a prompt, the original file's permissions were the cause. If the prompt persists, create a temporary Outlook profile and add the PST there; a prompt in a clean profile points to the file itself being **outlook pst password protected** rather than a profile glitch.

## Verification
After any change, reopen Outlook and access the archive. Success means the folder tree appears without a password prompt. If the prompt returns, stop and record the exact message.

## Rollback note
Before editing permissions or moving files, keep a backup copy of the PST. If a step makes things worse, restore the backup and return to the previous state.

If the prompt still blocks you, [ask for help](/#consult) before attempting further changes.
