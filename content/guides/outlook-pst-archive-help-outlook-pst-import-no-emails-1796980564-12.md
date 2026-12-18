---
title: "Imported PST Shows No Messages: Check the Import Target Before You Rebuild"
description: "The import wizard finished but the mailbox shows no imported mail. Check the target folder, import scope, and view filter to confirm where the messages went."
seo_title: "Imported PST Shows No Messages: Verify the Import Target"
seo_description: "The import wizard finished but the mailbox shows no imported mail. Check the target folder, import scope, and view filter to confirm where the messages went."
keywords:
  - "outlook pst import no emails"
date: 2026-12-18T11:03:54+08:00
publishDate: 2026-12-18T11:03:54+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You finished the import wizard, but the target mailbox shows no imported mail, and you have not yet confirmed where the messages were placed.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Confirm the import target

Open the import wizard again and read the selected destination on the final screen. If it points to a subfolder or a second data file rather than the mailbox root, the messages are there but not where you are looking. In the folder pane, expand every top-level folder under the target account and check each one for a new subfolder named after the source PST.

## Check the import scope

If the wizard was set to import only selected folders, confirm the Inbox and Sent Items were ticked. A common cause of **outlook pst import no emails** is an import that completed with only a calendar or contacts folder selected. Re-run the import with the top-level PST folder selected and the include-subfolders option enabled.

## Rule out a view filter

Click the target folder, then View > Current View > Messages, and clear any active filter with View > Reset View. If the status bar shows a filter applied, the messages exist but are hidden.

## Verification test

Create a test folder in the target mailbox, import a single known PST folder into it, and confirm the message count matches the source. If it does, the original import went to a different location; if it does not, stop and diagnose the PST before importing more.

## Rollback note

Before retrying, export the current target mailbox to a backup PST so you can restore its prior state if the second import duplicates items. If the checks above do not explain the empty view, [Ask for help](/#consult) before rebuilding the profile.
