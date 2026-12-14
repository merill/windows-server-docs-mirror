---
title: select commands | Microsoft Learn
description: Reference article for the select commands, which shifts the focus to a disk, partition, volume, or virtual hard disk (VHD).
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/select
platformId: cc3c3da6-241f-ff06-d848-43135faef8c7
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
document_id: 03f0f613-647d-f3d7-e13f-35e20d4d034e
document_version_independent_id: f65b409d-2800-40f7-dea8-40b3cf5ca36d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/select.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/select
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/select.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/select.md
---

# select commands

Shifts the focus to a disk, partition, volume, or virtual hard disk (VHD).

## Syntax

```
select disk
select partition
select vdisk
select volume
```

### Parameters

| Parameter | Description |
| --- | --- |
| [Select disk](select-disk) | Shifts the focus to a disk. |
| [Select partition](select-partition) | Shifts the focus to a partition. |
| [Select vdisk](select-vdisk) | Shifts the focus to a VHD. |
| [Select volume](select-volume) | Shifts the focus to a volume. |

#### Remarks

- If a volume is selected with a corresponding partition, the partition will be automatically selected.
- If a partition is selected with a corresponding volume, the volume will be automatically selected.

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)