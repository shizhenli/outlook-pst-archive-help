---
title: "When the PST Repair Tool Can't Find Your Archive File"
description: "Outlook says your archive PST cannot be opened or is corrupt, but the repair tool cannot find the file. Check the real path, permissions, and hidden extensions before you repair."
seo_title: "Outlook PST Repair Tool Cannot Find File: Fix the Path"
seo_description: "Outlook says your archive PST cannot be opened or is corrupt, but the repair tool cannot find the file. Check the real path, permissions, and hidden extensions before you repair."
keywords:
  - "outlook pst repair tool cannot find file"
date: 2026-11-28T22:14:41+08:00
lastmod: 2026-11-29T21:23:26+08:00
publishDate: 2026-11-28T22:14:41+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You are in classic Outlook, the archive PST will not open, and the repair tool reports it cannot find the file you just selected.

## Confirm the actual file path

Open File Explorer, paste the archive path from Outlook's account settings into the address bar, and press Enter. If Explorer opens the folder, compare the exact filename and extension with what the repair tool is using. A path that is unavailable does not prove the disk is disconnected; the PST may have been moved, renamed, or stored on an offline network share. Check Outlook's account settings for the original location, then search local drives for the PST. Copy the PST to a local folder such as C:\Users\YourName\Documents\Archive, then browse to that copy in the repair tool. The result you want is the tool listing the file and starting a scan; if it still says the file is missing, the selected item is a shortcut or a zero-byte placeholder, not the PST.

## Check hidden extensions and permissions

In File Explorer, enable file name extensions. A file named archive.pst.pst or archive.pst.tmp is not the archive. Rename only a copy, never the original. Right-click the PST, choose Properties, and confirm it is not marked read-only and that your Windows account has full control. A permission denial often surfaces as a missing file. If the tool still cannot see it, the **outlook pst repair tool cannot find file** error is usually a path or access problem, not corruption.

## Verify before repairing

Make a copy of the PST first. Close classic Outlook completely, then run SCANPST on the copy and confirm it completes a scan. Then open the repaired copy in Outlook via File, Open, Outlook Data File. Do not run the repair tool against the only original file.

## Rollback note

Keep the original PST untouched until the repaired copy opens and shows your folders. If the repair fails, keep the copy for diagnostics and retry with a fresh copy from the original.

If the path is correct and permissions are fine but the tool still fails, include the exact path, filename/extension, Outlook version, error text, and whether the PST is local or on a network share in your request. [Ask for help](/#consult) before running further repairs.
