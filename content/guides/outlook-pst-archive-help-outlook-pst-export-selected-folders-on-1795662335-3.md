---
title: "PST Export Finishes Without the Expected Folders: Fixing a Partial Selection"
description: "Export completes but selected folders are absent? Learn how to verify your selection, check subfolder inclusion, and recover a partial PST export in classic Outlook."
seo_title: "Outlook PST Export Selected Folders Only Missing? Fix It"
seo_description: "Export completes but selected folders are absent? Learn how to verify your selection, check subfolder inclusion, and recover a partial PST export in classic Outlook."
keywords:
  - "outlook pst export selected folders only"
date: 2026-11-29T11:03:23+08:00
publishDate: 2026-11-29T11:03:23+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You selected specific folders for export, but the finished PST contains only some of them, leaving you unsure whether the export or your selection was at fault.

## Confirm What You Actually Selected

Reopen the export wizard and review the folder tree before running it again. In classic Outlook, a checked parent folder does not always include its subfolders unless the child boxes are also checked. Expand every branch and note which boxes are ticked. If a subfolder is unchecked, it will be absent by design. This is the most common cause of a partial result when you attempt **outlook pst export selected folders only**.

## Check the Filter and Date Range

In the export dialog, inspect the filter settings. A date range or category filter can silently exclude items inside a selected folder, making the folder appear empty or missing. Set the filter to no restriction and export again to a new file. If the folders now appear, the filter was the culprit.

## Run a Verification Test

Create a small test PST by exporting just one parent folder with all its subfolders checked. Open the new PST via File > Open & Export > Open Outlook Data File and expand the tree. If the subfolders appear, your selection method is sound and the earlier file was incomplete. If they do not, the parent-child selection is still the issue.

## Rollback and Recovery

Do not delete your original PST or archive until the new file is verified. If the export overwrote a previous file, restore it from your backup or the Recycle Bin before retrying. Keep the partial PST renamed as a reference.

If the checks above do not restore the expected folders,

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult) before making further changes.
