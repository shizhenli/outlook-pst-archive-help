---
title: "Outlook PST Import No Emails: Why the Import Wizard Finishes Empty"
description: "Import wizard completed but your Outlook PST shows no emails? Follow these exact checks to diagnose the empty import and recover your mail safely."
seo_title: "Outlook PST Import No Emails: Targeted Troubleshooting"
seo_description: "Import wizard completed but your Outlook PST shows no emails? Follow these exact checks to diagnose the empty import and recover your mail safely."
keywords:
  - "outlook pst import no emails"
date: 2026-12-10T11:02:27+08:00
publishDate: 2026-12-10T11:02:27+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You finished the import wizard, but the target mailbox still shows no messages, leaving you unsure whether the archive was read at all.

## Confirm what the wizard actually imported

Open File > Open & Export > Import/Export and repeat the wizard only up to the file selection screen. Write down the exact PST path shown. Then close the wizard and open that path in File Explorer. If the file is 265 KB or smaller, it is likely an empty or placeholder PST, not your archive. A healthy archive is normally much larger. Also check the import options step: if the wizard was set to import only a subfolder, the inbox may have been skipped.

## Check the target location

In Outlook, expand every store in the folder pane, including any secondary mailbox or archive entry. Use the search box with All Outlook Items selected and search for a known sender from the archive. If results appear only under a different store, the import succeeded but landed elsewhere. This is the most common cause of **outlook pst import no emails** confusion.

## Verification test

Create a test folder in the target mailbox, import a single small known folder into it, and confirm the message count changes. If the count stays at zero, the source PST is unreadable or empty; stop and repair or re-export it before retrying.

## Rollback and recovery

Before any retry, copy the original PST to a backup location and keep it unchanged. If duplicate folders appear after a second import, delete only the newly created duplicates, not the original store. If the source PST remains empty after these checks, do not overwrite it.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

[Ask for help](/#consult) with the file size and wizard path before making further changes.
