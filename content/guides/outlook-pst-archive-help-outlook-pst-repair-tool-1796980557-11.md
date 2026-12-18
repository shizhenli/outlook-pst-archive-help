---
title: "Archive PST Won't Open: Run These Checks Before Repair"
description: "Before using an outlook pst repair tool, follow these checks to confirm the archive's condition and avoid unnecessary repairs when Outlook reports the file cannot be opened or is corrupt."
seo_title: "Outlook PST Repair Tool: Archive Won't Open – Pre-Diagnosis Checks"
seo_description: "Before using an outlook pst repair tool, follow these checks to confirm the archive's condition and avoid unnecessary repairs when Outlook reports the file cannot be opened or is corrupt."
keywords:
  - "outlook pst repair tool"
date: 2026-12-18T09:04:14+08:00
publishDate: 2026-12-18T09:04:14+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You double-click your archive PST in Outlook, and instead of folders you get an error that the file cannot be opened or is corrupt.

## Confirm the file is actually the problem

Close Outlook completely. In File Explorer, navigate to the PST, right-click it, choose Properties, and note the size. A 0 KB file or one far smaller than you remember points to truncation, not ordinary corruption. Next, copy the PST to a local drive (not a network share) and try opening that copy via File > Open & Export > Open Outlook Data File. If the copy opens, the original path or drive is the culprit; if it fails identically, the file itself needs attention.

## Rule out profile and lock issues

Open Outlook and check File > Account Settings > Data Files: is the archive still listed and set as default for new mail? If it is missing, re-add it rather than repairing. Also confirm no second Outlook process is running in Task Manager, since a lingering process holds the file locked and produces the same error.

## Interpret the result before repairing

If the copied PST fails with the same message, back up the original file first. Then run scanpst.exe (found under Program Files\Microsoft Office\root\OfficeXX) against the copy, not the original. If scanpst reports errors it cannot fix, or the file still will not mount, a dedicated **outlook pst repair tool** is the safer next step than repeated scans.

## Verification test

After any repair, reopen the PST in Outlook, expand the folder tree, open three random messages, and send one test item to the archive. Success means folders display and the test item lands without error.

## Rollback note

Keep the untouched original PST until the repaired copy passes the verification test. If repair worsens things, restore the original and stop.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

If the archive still refuses to open, [Ask for help](/#consult) before deleting anything.
