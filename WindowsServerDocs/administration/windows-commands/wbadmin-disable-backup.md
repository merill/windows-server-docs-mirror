---
title: wbadmin disable backup | Microsoft Learn
description: Reference article for the wbadmin disable backup command, which stops running the existing scheduled daily backups.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wbadmin-disable-backup
platformId: 0a94f38d-f32a-b2a7-8197-f9ce1241ad20
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: windows-commands
ms.update-cycle: 1095-days
ms.topic: reference
ms.author: roharwoo
author: robinharwood
ms.date: 2017-10-16T00:00:00Z
document_id: a008c148-abc2-f624-9c5a-a0f88b7d853a
document_version_independent_id: e6309279-4424-9093-27e2-78e3ec2ff146
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/wbadmin-disable-backup.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/wbadmin-disable-backup
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/wbadmin-disable-backup.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/wbadmin-disable-backup.md
---

# wbadmin disable backup

Stops running the existing scheduled daily backups.

To disable a scheduled daily backup using this command, you must be a member of the **Administrators** group, or you must have been delegated the appropriate permissions. In addition, you must run **wbadmin** from an elevated command prompt, by right-clicking **Command Prompt**, and then selecting **Run as administrator**.

## Syntax

```
wbadmin disable backup [-quiet]
```

### Parameters

| Parameter | Description |
| --- | --- |
| -quiet | Runs the command without prompts to the user. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [wbadmin command](wbadmin)
- [wbadmin enable backup command](wbadmin-enable-backup)