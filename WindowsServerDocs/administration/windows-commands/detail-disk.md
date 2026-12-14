---
title: detail disk | Microsoft Learn
description: Reference article for the detail disk command, which displays the properties of the selected disk and the volumes on that disk.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/detail-disk
platformId: f0cff53f-8037-a22a-55be-1d835a6153a1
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
document_id: 0746e2df-8460-4339-8390-2340bbb95648
document_version_independent_id: 2024f23f-c6c7-b146-3241-eda36b17ee7b
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/detail-disk.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/detail-disk
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/detail-disk.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/detail-disk.md
---

# detail disk

Displays the properties of the selected disk and the volumes on that disk. Before you begin, you must select a disk for this operation to succeed. Use the [select disk](select-disk) command to select a disk and shift the focus to it. If you select a virtual hard disk (VHD), this command will show the disk's bus type as *Virtual*.

## Syntax

```
detail disk
```

## Examples

To see the properties of the selected disk, and information about the volumes in the disk, type:

```
detail disk
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [detail command](detail)