---
title: "PST Password Prompt Repeats: Diagnose the Blocked Access Before Resetting"
description: "When Outlook keeps asking for a PST password you no longer have, use these targeted checks to confirm the block, test access safely, and recover without losing the archive."
seo_title: "Outlook PST Password Protected: Fix a Repeating or Blocked Prompt"
seo_description: "When Outlook keeps asking for a PST password you no longer have, use these targeted checks to confirm the block, test access safely, and recover without losing the archive."
keywords:
  - "outlook pst password protected"
date: 2026-12-15T11:03:55+08:00
publishDate: 2026-12-15T11:03:55+08:00
draft: false
categories:
  - "Email Archive"
category_slug: "email-archive"
---

You open your classic Outlook archive and the password box appears, but the password you remember is rejected or the prompt keeps returning before you can finish any diagnosis.

![Outlook folder tree beside a PST archive verification checklist](/images/service-detail-960.webp "Outlook PST folder and attachment check")

## Confirm the prompt is a PST-level block

Close Outlook completely. Locate the PST file in File Explorer, right-click it, and choose Properties. If the General tab shows a size and the file opens only after a password, the archive itself is **outlook pst password protected** rather than the Outlook profile being corrupted. Note the exact prompt text: a single password box points to the PST; repeated credential windows usually point to the profile. This distinction decides your next step.

## Test with a copy, not the original

Copy the PST to a separate folder and try opening the copy. If the same prompt appears, the password is stored in the file, not in Outlook. If the copy opens without a prompt, your original profile is holding stale credentials. In that case, create a new Outlook profile and attach the copy to test access. Record whether the prompt appears once or repeats; a repeating prompt after a correct entry suggests the file is locked by another process.

## Recovery and rollback

Before any reset attempt, keep the original PST untouched and work only on the copy. If a password reset tool or repair step fails, delete the copy and return to the original file; no data is lost because the source was never modified. Do not overwrite the original during testing.

## Verification

After any change, reopen the copy in Outlook and confirm the archive tree loads without a prompt. If the prompt still blocks access, stop and [Ask for help](/#consult) with the exact prompt wording and whether it repeats.
