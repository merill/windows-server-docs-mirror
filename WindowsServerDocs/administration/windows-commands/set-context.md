---
title: Set context | Microsoft Learn
description: Reference article for the set context command, which sets the context for shadow copy creation.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/set-context
platformId: 3788d9a5-64a7-cab5-ec05-52c816cd0e27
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
document_id: ba12ebe0-fc8d-6353-8f37-482507a51e4e
document_version_independent_id: cc9deb71-e8e6-05bf-a10e-6a431e682fab
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/set-context.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/set-context
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/set-context.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/set-context.md
---

# Set context

Sets the context for shadow copy creation. If used without parameters, **set context** displays help at the command prompt.

## Syntax

```
set context {clientaccessible | persistent [nowriters] | volatile [nowriters]}
```

### Parameters

| Parameter | Description |
| --- | --- |
| clientaccessible | Specifies that the shadow copy is usable by client versions of Windows. This context is persistent by default. |
| persistent | Specifies that the shadow copy persists across program exit, reset, or restart. |
| volatile | Deletes the shadow copy on exit or reset. |
| nowriters | Specifies that all writers are excluded. |

## Examples

To prevent shadow copies from being deleted when you exit DiskShadow, type:

```
set context persistent
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [set metadata command](set-metadata)
- [set option command](set-option)
- [set verbose command](set-verbose)