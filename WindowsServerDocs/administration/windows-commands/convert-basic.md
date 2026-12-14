---
title: convert basic | Microsoft Learn
description: Reference article for the convert basic command, which converts an empty dynamic disk to a basic disk.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/convert-basic
platformId: 58ea2e1e-3b17-3805-0c83-56bfd5471bcd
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
document_id: c141f68d-7da4-262e-1c61-0b213de71f3a
document_version_independent_id: 26cb74a2-ce9e-d786-f039-fab488f1f0f6
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/convert-basic.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/convert-basic
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/convert-basic.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/convert-basic.md
---

# convert basic

Converts an empty dynamic disk to a basic disk. A dynamic disk must be selected for this operation to succeed. Use the [select disk command](select-disk) to select a dynamic disk and shift the focus to it.

Important

The disk must be empty to convert it to a basic disk. Back up your data, and then delete all partitions or volumes before converting the disk.

Note

For instructions regarding how to use this command, see [Change a Dynamic Disk Back to a Basic Disk](/en-us/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/cc755238%28v=ws.11%29)).

## Syntax

```
convert basic [noerr]
```

### Parameters

| Parameter | Description |
| --- | --- |
| noerr | For scripting only. When an error is encountered, DiskPart continues to process commands as if the error did not occur. Without this parameter, an error causes DiskPart to exit with an error code. |

## Examples

To convert the selected dynamic disk to basic, type:

```
convert basic
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [convert command](convert)