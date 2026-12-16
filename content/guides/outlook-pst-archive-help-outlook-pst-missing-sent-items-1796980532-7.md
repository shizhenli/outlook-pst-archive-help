---
title: "Outlook PST Missing Sent Items After Export: Restore the Missing Folder"
description: "Export finished but Sent Items folder is absent from the new PST? Follow these targeted checks to restore the missing folder and verify the export."
seo_title: "Fix Outlook PST Missing Sent Items After Export"
seo_description: "Export finished but Sent Items folder is absent from the new PST? Follow these targeted checks to restore the missing folder and verify the export."
keywords:
  - "outlook pst missing sent items"
date: 2026-12-16T11:03:56+08:00
publishDate: 2026-12-16T11:03:56+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You exported your classic Outlook PST archive, but the new PST is missing the Sent Items folder, leaving you unable to find sent messages.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Confirm the folder exists in the source PST
Open the original PST in Outlook. Expand the folder tree and check whether Sent Items is present. If it is absent there, the export cannot include it. If it is present, note its exact name and parent folder.

## Check export scope and filters
In the export wizard, verify that Sent Items is selected. A common mistake is selecting only the parent folder without its subfolders. Also check any date or filter settings that might exclude sent messages. If a filter is active, remove it and repeat the export to a new file.

## Inspect the new PST after export
Open the newly created PST in Outlook. If Sent Items is still missing, the export likely skipped it due to a corrupted source folder or a profile conflict. Close Outlook, rename the new PST to avoid confusion, and try exporting again with only Sent Items selected. This isolates the folder and reduces the chance of a partial export.

## Verification test
After re-export, open the new PST and confirm Sent Items appears and contains the expected messages. Send a test email from the same account, then export again to see if the new sent item is included. If it is, the export is now capturing the folder correctly.

## Rollback and recovery
Keep the original PST unchanged until verification passes. If the new export still lacks Sent Items, do not delete the source. Instead, use Outlook's repair tool (scanpst.exe) on a copy of the source PST, then retry the export. For persistent **outlook pst missing sent items** issues, consider professional assistance to avoid data loss.

If these steps do not restore the folder, [Ask for help](/#consult) for a guided diagnosis.
