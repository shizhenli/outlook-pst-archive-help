---
title: "PST Export Completes but Inbox Folders Are Missing: A Targeted Fix"
description: "PST export finished but inbox folders are missing? Diagnose the export scope, folder selection, and view filters to restore the expected folder tree."
seo_title: "Outlook PST Missing Inbox Folders After Export: Targeted Fix"
seo_description: "PST export finished but inbox folders are missing? Diagnose the export scope, folder selection, and view filters to restore the expected folder tree."
keywords:
  - "outlook pst missing inbox folders"
date: 2026-12-12T09:06:01+08:00
publishDate: 2026-12-12T09:06:01+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

## Troubleshooting

You exported a local PST archive in classic Outlook, but the finished file is missing selected inbox folders or subfolders. Before assuming corruption, verify what the export actually included. First, reopen the source PST and confirm the missing folders exist there. If they are absent in the source too, the export cannot include them; restore or repair the source first. Next, check the export scope: in the Export Outlook Data File wizard, the root must be the correct PST and the Include subfolders box must be ticked. If you exported only a parent folder without subfolders, the child inbox folders will be absent. Also confirm you are not viewing the new PST through a filtered view; switch to Folder List view and clear any active filter. A common cause of **outlook pst missing inbox folders** is selecting individual folders instead of the mailbox root during export. To interpret results, compare the folder count in the source PST with the new PST using Folder List view; any mismatch means the export scope was incomplete, not that data was lost. Run this verification test: create a small test folder with one message in the source PST, export again with Include subfolders enabled, then open the new PST and confirm the test folder appears. If it does, repeat the export for the full folder tree. Before deleting or overwriting the original PST, keep a copy as a rollback point; if the new export still lacks folders, restore from that copy and re-export from the correct root. For a guided diagnosis, [ask for help](/#consult).

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")
