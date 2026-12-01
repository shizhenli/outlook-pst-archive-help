---
title: "Outlook PST Import No Emails: Why the Wizard Finishes Empty and How to Recover Your Mail"
description: "Imported PST shows no messages in classic Outlook? Follow these targeted checks to diagnose the empty import, verify results, and recover your mail safely."
seo_title: "Outlook PST Import No Emails: Targeted Fix for Empty Import"
seo_description: "Imported PST shows no messages in classic Outlook? Follow these targeted checks to diagnose the empty import, verify results, and recover your mail safely."
keywords:
  - "outlook pst import no emails"
date: 2026-12-01T09:04:02+08:00
publishDate: 2026-12-01T09:04:02+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You finished the import wizard, but the target mailbox shows no imported mail, leaving you stuck at the imported pst shows no messages step.

## Check the import destination and file state

First, confirm where Outlook sent the data. In Outlook, right-click the target mailbox root and choose Properties to note its exact name. Then go to File > Open & Export > Import/Export and repeat the wizard only far enough to read the selected destination; cancel before finishing. If the destination is a subfolder rather than the mailbox root, the messages may be hidden deeper in the tree. Expand all folders under the target account and search for a folder matching the PST name.

Next, verify the source PST is not empty or damaged. Open it directly with File > Open & Export > Open Outlook Data File. If the PST opens with messages, the file is intact and the import path is the issue. If it opens empty, the PST itself lacks content or is corrupt, and no import can succeed.

## Run a verification test

Create a test folder in the target mailbox, then import a single known PST folder into it using the wizard. If messages appear, the original destination was wrong. If not, check File > Account Settings > Data Files to ensure the PST is listed and not marked offline. Also run Scanpst.exe on the source PST before retrying. This **outlook pst import no emails** pattern usually points to a destination or file-integrity mismatch, not lost data.

## Rollback and recovery

Before retrying, export the target mailbox to a backup PST so you can restore its prior state. If the import created duplicate empty folders, delete only those folders after confirming the backup. For persistent cases,

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult) to review the PST and import path safely.
