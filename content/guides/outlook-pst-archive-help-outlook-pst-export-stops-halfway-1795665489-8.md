---
title: "Outlook PST Export Stops Halfway: Why Selected Folders Go Missing and How to Fix It"
description: "Fix an Outlook PST export that finishes without the expected folders. Step-by-step checks for classic Outlook with a local PST archive, including verification and rollback."
seo_title: "Outlook PST Export Stops Halfway: Why Selected Folders Go Missing and How to Fix It"
seo_description: "Fix an Outlook PST export that finishes without the expected folders. Step-by-step checks for classic Outlook with a local PST archive, including verification and rollback."
keywords:
  - "outlook pst export stops halfway"
date: 2026-12-12T11:05:20+08:00
publishDate: 2026-12-12T11:05:20+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You exported your local PST archive and the progress bar completed, but the new file is missing the folders you selected. This is a common symptom when an **outlook pst export stops halfway** in effect, even though Outlook reports success. The cause is usually a folder that Outlook cannot enumerate or write, so the export skips it silently.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Check the folder tree before exporting again

Open the source PST in classic Outlook and switch to Folder List view. Expand every parent folder you intend to export. If a subfolder shows a sync or permission warning, or fails to expand, note it. Then right-click the source root, choose Properties, and confirm the file is not marked read-only and has free disk space on its drive. A folder that will not expand is the one most likely to be dropped.

## Run a controlled test export

Create a new test PST and export only one parent folder with its subfolders. When the export finishes, open the test PST and compare the folder count against the source. If the subfolders appear, the fault is isolated to a specific folder; repeat with the next parent. If they are still absent, the source PST likely has a structural fault.

## Verify and recover

Before any repair, copy the original PST to a safe location. After each test, open the new PST and confirm the expected folders and a sample message are present. If a repair is needed, keep the copy so you can roll back. For a guided diagnosis of the specific folder that is being skipped, [ask for help](/#consult).
