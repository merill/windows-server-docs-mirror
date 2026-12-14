---
title: vssadmin list volumes - in Windows and Windows Server | Microsoft Learn
description: vssadmin list volumes shows all volumes that are eligible for shadow copies. Learn the command syntax and find related Windows commands.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/vssadmin-list-volumes
platformId: a18cba45-6f87-bc08-5112-20b83acedc22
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
author: robinharwood
ms.author: roharwoo
ms.date: 2026-09-07T00:00:00Z
ai-usage: ai-assisted
document_id: b13f474a-0ffa-1a5d-f81e-bb5f2c35c91e
document_version_independent_id: b13f474a-0ffa-1a5d-f81e-bb5f2c35c91e
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/vssadmin-list-volumes.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/vssadmin-list-volumes
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/vssadmin-list-volumes.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/vssadmin-list-volumes.md
---

# vssadmin list volumes - in Windows and Windows Server

The `vssadmin list volumes` command shows all volumes that are eligible for shadow copies. Use this command to identify which volumes you can shadow copy before you create or configure one.

## Syntax

```
vssadmin list volumes
```

## Examples

To list all volumes that are eligible for shadow copies, type:

```
vssadmin list volumes
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [vssadmin command](vssadmin)