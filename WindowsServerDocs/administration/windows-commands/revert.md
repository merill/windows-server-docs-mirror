---
title: revert | Microsoft Learn
description: Reference article for the revert command, which reverts a volume back to a specified shadow copy.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/revert
platformId: 4cfb5387-cb05-c630-6d53-6a9e1b71be8d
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
document_id: 4c2c3e6f-ad75-1e36-2c10-5495fe78738a
document_version_independent_id: 22e5d060-21e6-4f13-ad17-d0dee54718b0
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/revert.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/revert
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/revert.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/revert.md
---

# revert

Reverts a volume back to a specified shadow copy. This is supported only for shadow copies in the CLIENTACCESSIBLE context. These shadow copies are persistent and can only be made by the system provider. If used without parameters, **revert** displays help at the command prompt.

## Syntax

```
revert <shadowcopyID>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<shadowcopyID>` | Specifies the shadow copy ID to revert the volume to. If you don't use this parameter, the command displays help at the command prompt. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)