---
title: clean | Microsoft Learn
description: Reference article for the Diskpart clean command, which removes all partitions or volume formatting from the disk with focus.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/clean
platformId: 832189cc-8258-533e-2a70-3cf78160edae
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
document_id: 96a39faf-885a-39f1-28d2-0a6b2541b865
document_version_independent_id: 6330e3d8-5504-d10b-9a4c-22e5ba859031
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/clean.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/clean
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/clean.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/clean.md
---

# clean

Removes all partitions or volume formatting from the disk with focus.

Note

For a PowerShell version of this command, see [clear-disk command](/en-us/powershell/module/storage/clear-disk).

## Syntax

```
clean [all]
```

### Parameters

| Parameter | Description |
| --- | --- |
| all | Specifies that each and every sector on the disk is set to zero, which completely deletes all data contained on the disk. |

#### Remarks

- On master boot record (MBR) disks, only the MBR partitioning information and hidden sector information is overwritten.
- On GUID Partition Table (gpt) disks, the gpt partitioning information, including the Protective MBR, is overwritten. There is no hidden sector information.
- A disk must be selected for this operation to succeed. Use the **select disk** command to select a disk and shift the focus to it.

## Examples

To remove all formatting from the selected disk, type:

```
clean
```

## Related links

- [clear-disk command](/en-us/powershell/module/storage/clear-disk)
- [Command-Line Syntax Key](command-line-syntax-key)