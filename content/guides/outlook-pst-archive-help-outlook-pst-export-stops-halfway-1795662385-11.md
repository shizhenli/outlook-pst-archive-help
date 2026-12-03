---
title: "PST Export Completes but Selected Folders Are Missing: A Focused Fix for Subfolder Omissions"
description: "Export finishes but selected folders are absent from the new PST? Follow these targeted checks to restore the expected folder tree and verify the result."
seo_title: "Outlook PST Export Stops Halfway: Fix Missing Folders After Export"
seo_description: "Export finishes but selected folders are absent from the new PST? Follow these targeted checks to restore the expected folder tree and verify the result."
keywords:
  - "outlook pst export stops halfway"
date: 2026-12-03T09:04:03+08:00
publishDate: 2026-12-03T09:04:03+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You started a PST export from classic Outlook, and it finished without error, but the new file is missing the folders you explicitly selected. This is a common variant of **outlook pst export stops halfway** in effect: the process ends, yet the folder tree is incomplete.

## Check What Was Actually Selected

Open the export wizard again (File > Open & Export > Import/Export > Export to a file). Walk through to the folder selection step. Expand every parent folder. A checkmark on a parent does not always include subfolders. Select the parent, then tick "Include subfolders." If that option is greyed out, the parent is not fully selected. Note exactly which branches lack checkmarks.

## Verify the Source PST Is Fully Attached

In Outlook, right-click the archive PST root and choose Properties. Confirm the file path and that the PST is not marked read-only in Windows. A read-only or partially locked PST can export its root but skip nested folders. Close Outlook, then reopen the PST via File > Open & Export > Open Outlook Data File. If any folder fails to appear, the source PST has structural damage.

## Run a Controlled Test Export

Create a small test PST with only one parent folder and its subfolders. Export it. Open the result with File > Open & Export > Open Outlook Data File. If the subfolders appear, the original selection was the issue. If they do not, run Scanpst.exe on the source PST before retrying the full export.

## Rollback Note

Keep the original PST untouched until the new export is verified. If the test export also loses folders, do not delete or overwrite the source; work from a copy.

If these checks do not restore the expected folder tree,

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult).
