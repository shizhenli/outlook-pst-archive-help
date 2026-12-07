---
title: "PST Export Missing Sent Items? Check Folder Selection and Export Scope"
description: "PST export finishes but sent items are absent? Diagnose folder selection, subfolder scope, and view filters to restore the expected folders."
seo_title: "Fix: Outlook PST Export Missing Sent Items After Completion"
seo_description: "PST export finishes but sent items are absent? Diagnose folder selection, subfolder scope, and view filters to restore the expected folders."
keywords:
  - "outlook pst missing sent items"
date: 2026-12-07T11:03:53+08:00
publishDate: 2026-12-07T11:03:53+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You exported a PST from classic Outlook and the new file opened fine, but the sent items folder you expected is simply not there.

## Confirm the export scope before anything else

Re-run the export wizard and stop at the folder selection screen. Expand every parent folder. A checked parent does not always include unchecked subfolders, so verify the sent items folder itself has a checkmark, not just its parent. If it is unchecked, that alone explains the missing folder. Also confirm you chose the option to include subfolders, not just the top-level item.

## Check the source view for hidden items

Open the original PST in Outlook and switch to the sent items folder. Change the view to show all items, including hidden ones, and clear any active filter. If the folder appears empty under a filter but populated under all items, the export copied what was visible. This is a common cause of **outlook pst missing sent items** after a clean export.

## Interpret the result precisely

If the folder is checked and visible but still absent from the new PST, the export likely skipped it due to a corrupted folder entry. If the folder is present but empty, the source view was filtered. If the folder is missing entirely, the selection step did not include it.

## Verification test

Create a small test folder with one message, export only that folder, and open the new PST. If it appears, your selection method works and the issue is specific to the sent items folder.

## Rollback note

Keep the original PST untouched until you confirm the new file contains everything. If the export overwrote a prior file, restore from your backup before retrying.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

If the folder remains absent after these checks, [ask for help](/#consult) with the exact selection screen details.
