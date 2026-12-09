---
title: "Outlook PST Missing Folders After Export: Diagnose the Folder Selection Gap"
description: "Export finished but folders are missing from your new PST? Learn how to diagnose the folder selection gap, verify the result, and recover safely."
seo_title: "Outlook PST Missing Folders After Export: Fix the Selection Gap"
seo_description: "Export finished but folders are missing from your new PST? Learn how to diagnose the folder selection gap, verify the result, and recover safely."
keywords:
  - "outlook pst missing folders"
date: 2026-12-09T11:03:57+08:00
publishDate: 2026-12-09T11:03:57+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You exported your archive to a new PST, but the process finished without the expected folders, leaving you with an incomplete file. This usually means the export scope did not match the folder tree you intended to copy.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Check the export scope before anything else

Open the export wizard again and stop at the folder selection screen. Expand every branch of the tree. If a folder or subfolder is unchecked, it will not be written to the new PST. Confirm that the top-level archive folder is selected and that its subfolders are included. A common trap is selecting only the parent, which may not carry subfolders if the view is collapsed. After adjusting, note the exact folder count shown in the wizard.

## Interpret the result correctly

If the wizard shows fewer folders than your source archive, the export will complete but omit them. This is not corruption; it is a scope mismatch. If the count matches but folders still vanish, the issue may be a damaged PST structure. Run the Inbox Repair Tool (scanpst.exe) on the source PST and review the log for repaired folders. A log showing zero repairs points back to selection, not damage.

## Verification test

Create a small test export of one parent folder with two subfolders. Open the new PST and confirm all three appear. If they do, repeat the full export with the corrected scope. If they do not, repair the source before retrying.

## Rollback and recovery

Keep the original PST untouched until verification passes. If the new PST is incomplete, delete it and re-export from the source rather than merging, which can duplicate items. For persistent **outlook pst missing folders** after a corrected scope, [ask for help](/#consult) before making further changes.
