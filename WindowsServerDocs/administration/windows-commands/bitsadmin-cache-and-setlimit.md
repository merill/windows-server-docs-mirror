---
title: bitsadmin cache and setlimit | Microsoft Learn
description: Reference article for the bitsadmin cache and setlimit command, which sets the cache size limit.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-cache-and-setlimit
platformId: 400b6355-ff84-2ccc-a002-5e0b35d8e246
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
document_id: 7ae2b6ad-a587-27ff-d94f-96b4696a4f6b
document_version_independent_id: efccead6-617c-2a3c-9191-52e1adce73d1
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-cache-and-setlimit.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-cache-and-setlimit
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-cache-and-setlimit.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-cache-and-setlimit.md
---

# bitsadmin cache and setlimit

Sets the cache size limit.

## Syntax

```
bitsadmin /cache /setlimit percent
```

### Parameters

| Parameter | Description |
| --- | --- |
| percent | The cache limit defined as a percentage of the total hard disk space. |

## Examples

To set the cache size limit to 50%:

```
bitsadmin /cache /setlimit 50
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin cache command](bitsadmin-cache)