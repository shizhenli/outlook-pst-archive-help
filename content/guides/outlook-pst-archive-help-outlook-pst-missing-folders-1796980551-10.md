---
title: "Diagnosing Why Your PST Export Skips Folders Before You Rebuild Anything"
description: "Export finished but folders are absent? Run this controlled diagnosis for outlook pst missing folders, verify the result, and know how to roll back safely."
seo_title: "Outlook PST Missing Folders After Export: Diagnose Before Rebuilding"
seo_description: "Export finished but folders are absent? Run this controlled diagnosis for outlook pst missing folders, verify the result, and know how to roll back safely."
keywords:
  - "outlook pst missing folders"
date: 2026-12-17T11:03:56+08:00
publishDate: 2026-12-17T11:03:56+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You exported your local PST archive, the progress bar completed, but the new file is missing selected folders or subfolders you expected to see.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Confirm What the Export Actually Copied

Before changing anything, open the new PST in Outlook using File > Open & Export > Open Outlook Data File. Expand every top-level folder and compare the tree against the source PST side by side. Interpretation matters: if a parent folder exists but its subfolders are absent, the export likely filtered by date or item type rather than skipping the folder itself. If an entire branch is gone, the source PST may have a damaged folder table. Note exactly which branches are missing and whether they contain only old items, only sent items, or only subfolders.

## Check the Export Scope and Filters

Re-run the export wizard only far enough to read the options, then cancel. Confirm the selected root includes the missing branches and that no date range or filter is applied. In the source PST, right-click each missing folder and check Properties > Folder Size; a zero-item folder can export as an empty structure or be omitted depending on the wizard path. This is the most common cause of **outlook pst missing folders**, and it is fixed by re-exporting the correct root with filters cleared.

## Verification Test

Create a small test folder in the source PST with two messages, export that single branch to a temporary PST, and open it. If the test folder and messages appear, your export settings are sound and the original omission was scope-related. If they do not, stop and treat the source PST as suspect.

## Rollback and Recovery

Keep the original PST untouched and rename the incomplete export rather than deleting it. If the test fails, run scanpst.exe on a copy of the source before any further export. For a guided review of the folder tree, [Ask for help](/#consult).
