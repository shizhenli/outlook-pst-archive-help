---
title: "Outlook PST Import Completes but No Messages Appear: A Targeted Fix"
description: "The import wizard finished but your mailbox shows no imported mail. Follow these checks to diagnose and fix an Outlook PST import that shows no messages."
seo_title: "Outlook PST Import Shows No Messages: Fix the Empty Import"
seo_description: "The import wizard finished but your mailbox shows no imported mail. Follow these checks to diagnose and fix an Outlook PST import that shows no messages."
keywords:
  - "outlook pst import shows no messages"
date: 2026-12-05T09:04:04+08:00
publishDate: 2026-12-05T09:04:04+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

## Check the import destination and filter

You ran the import wizard, it completed, but the target mailbox shows no imported mail. First, confirm where Outlook actually placed the data. In the Import/Export wizard, the default is often the current mailbox, not the archive you intended. Open the folder list (Ctrl+6) and look for a new top-level folder or subfolder under the inbox. If you see nothing, the import may have targeted a different profile or data file. Next, verify the view is not filtering. Switch to the folder you expect, then View > Current View > Messages, and clear any filter (View > View Settings > Filter > Clear All). Also check View > Folder Pane > Normal and ensure the folder is not collapsed. If the folder exists but appears empty, right-click it and choose Properties > Folder Size to see whether items are counted. A zero count means the import did not write data; a nonzero count with no visible items points to a view or filter issue.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Run a verification test

Create a test subfolder under the inbox, then import a small known PST into that specific folder using File > Open & Export > Import/Export > Import from another program or file > Outlook Data File (.pst). Select the test folder as the destination. After completion, open the test folder and confirm the items appear. If they do, your original import likely went to a different location or was filtered. If they do not, the source PST may be damaged or empty. Use Scanpst.exe on the source file before retrying. If the problem persists, this **outlook pst import shows no messages** behavior usually means the destination was misselected or the PST needs repair.

## Rollback and recovery

Before retrying, export a backup of the target mailbox to a new PST so you can restore its prior state. If duplicate or misplaced items appear, delete the imported folder rather than the original mailbox. For guided diagnosis, [ask for help](/#consult).
