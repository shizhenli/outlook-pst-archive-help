---
title: "Outlook PST Repair ScanPST Errors: When the Archive Won't Open"
description: "Resolve ScanPST errors that leave your archive PST unopenable. Follow targeted checks, interpret results, and verify recovery before proceeding."
seo_title: "Outlook PST Repair ScanPST Errors: When the Archive Won't Open"
seo_description: "Resolve ScanPST errors that leave your archive PST unopenable. Follow targeted checks, interpret results, and verify recovery before proceeding."
keywords:
  - "outlook pst repair scanpst errors"
date: 2026-12-13T09:04:15+08:00
publishDate: 2026-12-13T09:04:15+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You're in classic Outlook, trying to open a local archive PST, and Outlook says the file can't be opened or is corrupt—so you're stuck before any controlled diagnosis. Here's a focused path to get past that block.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Check the file and its lock state

First, confirm the PST isn't locked by another process. Close Outlook fully (check Task Manager for outlook.exe), then locate the PST file. Right-click it, choose Properties, and note its size and read-only status. If read-only is checked, clear it. Next, copy the PST to a local folder—not a network drive—and try opening the copy via File > Open & Export > Open Outlook Data File. If the copy opens, the original path or lock was the issue; if it fails identically, the file itself needs repair.

## Run ScanPST and read the result precisely

Close Outlook, then run ScanPST.exe (search for it in the Office folder). Browse to the PST, click Start, and let it complete. Interpretation matters: if it reports no errors, the file is structurally sound and the problem is likely profile or permission related—stop here and check the Outlook profile. If it finds errors and repairs them, run ScanPST a second and third time until it reports no errors; each pass can reveal new issues. If it stalls or returns repeated **outlook pst repair scanpst errors** on the same file, do not keep looping—make a backup copy of the PST before any further attempt.

## Verify the repair

Reopen Outlook and open the archive PST. Confirm you can expand the folder tree and open at least one recent message. If it opens but folders are missing, that's a different failure—don't assume success.

## Rollback note

Keep the pre-repair copy until you've verified the archive opens and key messages are present. If ScanPST makes things worse, restore that copy and seek guided diagnosis. For a controlled next step, [ask for help](/#consult).
