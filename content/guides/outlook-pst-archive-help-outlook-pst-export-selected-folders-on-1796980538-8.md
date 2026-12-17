---
title: "PST Export Finishes Without Selected Folders: Fix the Folder Selection Step"
description: "Your PST export completes but the folders you selected are absent. Check the folder-selection step, verify the export range, and recover a usable PST."
seo_title: "PST Export Missing Selected Folders: Fix Folder Selection"
seo_description: "Your PST export completes but the folders you selected are absent. Check the folder-selection step, verify the export range, and recover a usable PST."
keywords:
  - "outlook pst export selected folders only"
date: 2026-12-17T09:04:15+08:00
publishDate: 2026-12-17T09:04:15+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You selected several archive folders for export, but the finished PST contains only some of them or none of the subfolders you expected.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Confirm what was actually selected

In classic Outlook, open the export wizard again and stop at the folder list. Expand every parent folder with a plus sign. A parent folder can appear checked while its subfolders are not, so select each subfolder explicitly. Note whether the checkbox is filled or shaded; a shaded box usually means only part of that branch is included. If the export range is set to a date window, folders whose items fall outside it may look empty, so set the range to include all items for this test.

## Run a small verification export

Create a new test PST and export one parent folder plus one known subfolder, choosing the option to include subfolders. When it finishes, open the new PST with File > Open & Export > Open Outlook Data File and compare the folder tree against the source. If the subfolder appears, your earlier selection was incomplete; repeat the full export with every branch expanded. If it still does not appear, the source folder may be a search folder or a shared folder that cannot be exported directly, so copy its contents into a local folder first.

## Recover and retry safely

Keep the original archive untouched and delete only the incomplete output PST after you confirm the test file is correct. Before retrying the full **outlook pst export selected folders only** operation, close and reopen Outlook so the folder tree refreshes, then export to a new filename. If folders remain missing after these checks, stop repeating the export and [Ask for help](/#consult) so the archive can be diagnosed before further changes.
