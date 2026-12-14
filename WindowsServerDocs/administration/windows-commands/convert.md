---
title: convert | Microsoft Learn
description: Reference article for the convert command, which converts a disk from one disk type to another.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/convert
platformId: bd7b8087-b5ec-0ca0-12b1-668bfb6406ea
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
document_id: 18832de7-4378-648c-ccd4-651f6409715f
document_version_independent_id: 8811e117-00b9-fbde-b0dd-6e6d97bb875f
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/convert.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/convert
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/convert.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/convert.md
---

# convert

Converts a disk from one disk type to another.

## Syntax

```
convert basic
convert dynamic
convert gpt
convert mbr
```

### Parameters

| Parameter | Description |
| --- | --- |
| [convert basic command](convert-basic) | Converts an empty dynamic disk into a basic disk. |
| [convert dynamic command](convert-dynamic) | Converts a basic disk into a dynamic disk. |
| [convert gpt command](convert-gpt) | Converts an empty basic disk with the master boot record (MBR) partition style into a basic disk with the GUID partition table (GPT) partition style. |
| [convert mbr command](convert-mbr) | Converts an empty basic disk with the GUID Partition Table (GPT) partition style into a basic disk with the master boot record (MBR) partition style. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)