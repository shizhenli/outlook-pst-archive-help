---
title: "Why Sent Items Disappear from Your Exported PST (and How to Bring Them Back)"
description: "Exported PST missing Sent Items? Learn why classic Outlook skips folders during export and how to restore them with a controlled diagnosis."
seo_title: "Outlook PST Missing Sent Items: Fix Export Folder Omissions"
seo_description: "Exported PST missing Sent Items? Learn why classic Outlook skips folders during export and how to restore them with a controlled diagnosis."
keywords:
  - "outlook pst missing sent items"
date: 2026-11-29T09:03:25+08:00
publishDate: 2026-11-29T09:03:25+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You finished exporting your classic Outlook mailbox to a PST archive, but when you open the new file, the Sent Items folder is nowhere to be found.

## Confirm what the export actually copied

Open the new PST in Outlook using File > Open & Export > Open Outlook Data File. Expand the folder tree and compare it against the source mailbox. If Sent Items is absent while other folders appear, the export filter likely excluded it. Check the export wizard's folder selection: when you choose "Selected folders," subfolders are not always included unless you tick the parent checkbox. Also verify the source Sent Items folder is not empty or filtered by a view that hides items.

## Run a verification test

Create a test message in the source Sent Items folder, then repeat the export using "Include subfolders" explicitly. Open the resulting PST and confirm the test message appears. If it does, the original export simply omitted the folder selection. If it still does not, the source PST may have a damaged folder index, which explains your **outlook pst missing sent items** symptom.

## Repair and recover

Before repairing, copy the original PST to a safe location as a rollback point. Run Scanpst.exe against the source file, then re-export. If the folder still fails to appear, restore from that backup rather than overwriting the original. For persistent cases,

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult) to diagnose the folder structure safely.

## Prevent recurrence

Always export with the top-level mailbox selected and subfolders included, and verify folder counts immediately after export.
