---
title: create volume simple | Microsoft Learn
description: Reference article for the create volume simple command, which creates a simple volume on the specified dynamic disk.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/create-volume-simple
platformId: 1d0a0b50-49ba-1833-814f-2a978997f54c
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
document_id: e471656e-4ce9-f492-f997-6b8ebbcefe99
document_version_independent_id: 461b88d8-c280-b14f-4c8f-ad6605ec0141
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/create-volume-simple.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/create-volume-simple
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/create-volume-simple.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/create-volume-simple.md
---

# create volume simple

Creates a simple volume on the specified dynamic disk. After you create the volume, the focus automatically shifts to the new volume.

## Syntax

```
create volume simple [size=<n>] [disk=<n>] [align=<n>] [noerr]
```

### Parameters

| Parameter | Description |
| --- | --- |
| size=`<n>` | The size of the volume in megabytes (MB). If no size is given, the new volume takes up the remaining free space on the disk. |
| disk=`<n>` | The dynamic disk on which the volume is created. If no disk is specified, the current disk is used. |
| align=`<n>` | Aligns all volume extents to the closest alignment boundary. Typically used with hardware RAID Logical Unit Number (LUN) arrays to improve performance. `<n>` is the number of kilobytes (KB) from the beginning of the disk to the closest alignment boundary. |
| noerr | For scripting only. When an error is encountered, DiskPart continues to process commands as if the error did not occur. Without this parameter, an error causes DiskPart to exit with an error code. |

## Examples

To create a volume of 1000 megabytes in size, on disk 1, type:

```
create volume simple size=1000 disk=1
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [create command](create)