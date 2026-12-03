---
title: "PST Export Completes but Selected Folders Are Missing: Fix the Folder Selection Before You Re-export"
description: "Export finished but selected folders are absent from the new PST? Check folder selection, subfolder inclusion, and view filters before re-exporting."
seo_title: "PST Export Completes but Selected Folders Are Missing: Fix the Folder Selection Before You Re-export"
seo_description: "Export finished but selected folders are absent from the new PST? Check folder selection, subfolder inclusion, and view filters before re-exporting."
keywords:
  - "outlook pst missing folders"
date: 2026-11-30T09:03:50+08:00
publishDate: 2026-11-30T09:03:50+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You exported your archive to a new PST, the progress bar finished, but the folders you expected are not there. This is a specific failure of folder selection during export, not a sign that your data is gone.

## Check the export scope first
In Outlook, go to File > Open & Export > Import/Export > Export to a file > Outlook Data File (.pst). At the folder tree step, expand every parent folder and confirm each target folder has a checkmark. A checked parent does not always include subfolders unless you enable the subfolder option. If the Include subfolders box is unchecked, only the parent's direct items export. Result interpretation: if the missing folders are all children of a checked parent, that checkbox is your cause.

## Check the view and filters
Before exporting, switch to Folder List view (Ctrl+6) and confirm the missing folders actually exist in the source PST. If they appear only under a search folder or a filtered view, they may be hidden from the export tree. Clear any active filter (View > Reset View) and re-check.

## Verification test
Create a small test PST: export one parent folder with Include subfolders enabled, then open it via File > Open & Export > Open Outlook Data File. If the subfolders appear, your original selection was incomplete. This also confirms the source PST is readable.

## Rollback and recovery
Do not delete the original PST or the incomplete export. Keep both until verification passes. If a re-export still drops folders, the source PST may have structural damage; run Scanpst.exe on a copy, never the original. For persistent **outlook pst missing folders** after a clean selection,

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult) before further exports.

Re-export with explicit subfolder inclusion and a cleared view, then verify in a test PST.
