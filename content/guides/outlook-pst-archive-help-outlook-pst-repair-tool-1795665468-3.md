---
title: "Outlook PST Repair Tool: When Your Archive PST Will Not Open"
description: "A targeted troubleshooting guide for classic Outlook users whose local archive PST will not open or is reported as corrupt, including checks, verification, and rollback steps."
seo_title: "Outlook PST Repair Tool: Fix Archive PST That Will Not Open"
seo_description: "A targeted troubleshooting guide for classic Outlook users whose local archive PST will not open or is reported as corrupt, including checks, verification, and rollback steps."
keywords:
  - "outlook pst repair tool"
date: 2026-12-10T09:02:28+08:00
publishDate: 2026-12-10T09:02:28+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You double-click your archive PST in classic Outlook and instead of the folder tree you get a message that the file cannot be opened or is corrupt.

## Confirm the failure is with the archive, not the profile

Close Outlook, then reopen it and try the archive again from File > Open & Export > Open Outlook Data File. If the same error appears, the archive itself is the suspect. Next, locate the PST in File Explorer, right-click it, choose Properties, and confirm it is not marked read-only and sits on a local drive rather than a disconnected network path. A read-only flag or missing drive letter will produce open failures that look like corruption.

## Run the built-in scan before anything else

Use the inbox repair tool that ships with Outlook: search for SCANPST.EXE, browse to your archive PST, and run the scan. Read the result literally. If it reports no errors and offers repair, let it finish. If it cannot find the file or stops early, note the exact message; that tells you whether the path or the file structure is the problem. Only after that controlled diagnosis should you consider a third-party **outlook pst repair tool**, because a repair attempt on a healthy file can make recovery harder.

## Verification test

After any repair, reopen Outlook, attach the archive, and expand at least two subfolders. Send yourself a test message and drag it into an archive folder, then close and reopen Outlook to confirm the change persists. If the archive opens but folders are empty, stop and reassess rather than repairing again.

## Rollback note

Before repairing, copy the PST to a separate folder and keep the original untouched. If the repaired file opens worse than before, restore that copy and

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult) with the exact error text.
