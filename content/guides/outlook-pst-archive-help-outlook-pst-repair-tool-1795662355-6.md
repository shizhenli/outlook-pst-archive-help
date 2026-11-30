---
title: "Archive PST Will Not Open: A Controlled Diagnosis Before Repair"
description: "Classic Outlook reports your archive PST cannot be opened or is corrupt. Run these checks and a verification test before using any outlook pst repair tool."
seo_title: "Outlook PST Repair Tool: Fix 'Archive Cannot Be Opened' Safely"
seo_description: "Classic Outlook reports your archive PST cannot be opened or is corrupt. Run these checks and a verification test before using any outlook pst repair tool."
keywords:
  - "outlook pst repair tool"
date: 2026-11-30T11:03:50+08:00
publishDate: 2026-11-30T11:03:50+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You double-click your archive PST in classic Outlook and get a message that the file cannot be opened or is corrupt, so you want a controlled diagnosis before touching any repair utility.

## Confirm the file is reachable and not locked

Close Outlook completely, then open File Explorer and navigate to the PST location. Check the file exists and note its size. If the size is 0 KB or the file is missing, stop here: this is a path or permissions problem, not corruption. Next, look for a matching lock file (same name, .lock extension) and remove it only after Outlook is fully closed. Reopen Outlook and try the archive again. If it opens, the lock was the cause; no repair is needed.

## Run a scan on a copy, never the original

Make a copy of the PST to a local drive with free space. In classic Outlook, use the built-in Inbox Repair Tool (scanpst.exe) against the copy. Interpret the result precisely: if the scan reports no errors, the file is structurally sound and the failure is likely a profile or permission issue. If it reports errors and repairs them, retry opening the copy. Only if the copy still fails should you consider a third-party **outlook pst repair tool**, and only on the copy.

## Verification test

After any repair, open the copy in Outlook and check that the folder tree matches what you expect, then open three recent messages and one calendar item. If all load, the archive is usable.

## Rollback note

Keep the original PST untouched until the copy opens cleanly. If repair worsens the copy, delete it and return to the original.

If these steps do not resolve it,

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult).
