---
title: list shadows | Microsoft Learn
description: Reference article for the list shadows command, which lists persistent and existing non-persistent shadow copies that are on the system.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/list-shadows
platformId: 56360d6e-6863-d530-d9f0-55f497bc2d5f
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
document_id: 59b10ada-9fb7-ef8a-13cf-528f11d47625
document_version_independent_id: 45f1cf0b-f6b1-ff68-8341-7a06a18adbe7
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/list-shadows.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/list-shadows
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/list-shadows.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/list-shadows.md
---

# list shadows

Lists persistent and existing non-persistent shadow copies that are on the system.

## Syntax

```
list shadows {all | set <setID> | id <shadowID>}
```

### Parameters

| Parameter | Description |
| --- | --- |
| all | Lists all shadow copies. |
| set `<setID>` | Lists shadow copies that belong to the specified Shadow Copy Set ID. |
| id `<shadowID>` | Lists any shadow copy with the specified shadow copy ID. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)