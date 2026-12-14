---
title: "Outlook Archive PST Will Not Open: Clearing a Repeating PST Password Prompt"
description: "Stuck at a repeating PST password prompt in classic Outlook? Run these targeted checks to confirm whether the prompt is a password issue or a damaged archive before you change anything."
seo_title: "Fix: Outlook Archive PST Will Not Open at the Password Prompt"
seo_description: "Stuck at a repeating PST password prompt in classic Outlook? Run these targeted checks to confirm whether the prompt is a password issue or a damaged archive before you change anything."
keywords:
  - "outlook archive pst will not open"
date: 2026-12-14T09:04:18+08:00
publishDate: 2026-12-14T09:04:18+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You double-click your archive folder and classic Outlook immediately asks for a PST password you no longer have, or the same prompt returns no matter what you type.

## Confirm what the prompt is actually asking

First, cancel the prompt once and look at the folder list. If the archive name appears greyed out with a lock or error marker, Outlook is treating the file as password-protected rather than corrupt. If the prompt reappears within seconds without any click from you, note whether it follows a send/receive cycle or a folder switch. A prompt tied to send/receive usually points to a stale profile entry, not the file itself.

Next, locate the PST path under File, Account Settings, Data Files. Confirm the file exists at that exact path and that its size is plausible. A zero-byte or missing file produces different errors, so rule that out first.

## Test with a copy, not the original

Close Outlook fully. Copy the PST to a separate folder and try opening the copy through File, Open, Outlook Data File. If the copy prompts once and then opens, the original profile entry is the problem; remove and re-add the data file. If the copy also loops at the prompt, treat the archive as password-locked or damaged, which is the usual reason an **outlook archive pst will not open** cleanly.

## Rollback note

Before removing any data file entry, export the current profile settings or note the exact path. If the archive fails to reattach, you can restore the original entry and return to the starting state without data loss.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

If the prompt persists on a verified copy, stop guessing at passwords and get a targeted diagnosis through [Ask for help](/#consult).
