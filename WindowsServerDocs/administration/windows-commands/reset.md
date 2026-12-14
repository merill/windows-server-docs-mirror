---
title: reset | Microsoft Learn
description: Reference article for the reset command, which resets DiskShadow.exe to the default state.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reset
platformId: 05ce9b03-c47d-8542-897f-7c5e207d2e20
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
document_id: 2c26bae8-e7f5-597d-be01-5031228a1a38
document_version_independent_id: 14f0182c-148a-a4a2-c5e5-4c3f9db618e2
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/reset.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/reset
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/reset.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/reset.md
---

# reset

Resets DiskShadow.exe to the default state. This command is especially useful in separating compound DiskShadow operations, such as **create**, **import**, **backup**, or **restore**.

> 
> [!IMPORTANT After you run this command, you will lose state information from commands, such as **add**, **set**, **load**, or **writer**. This command also releases IVssBackupComponent interfaces and loses non-persistent shadow copies.

## Syntax

```
reset
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [create command](create)
- [import command](import_1)
- [backup command](begin-backup)
- [restore command](begin-restore)
- [add command](add)
- [set command](set)
- [load command](reg-load)
- [writer command](writer)