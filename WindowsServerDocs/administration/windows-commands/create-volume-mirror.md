---
title: create volume mirror | Microsoft Learn
description: Reference article for the create volume mirror command, which creates a volume mirror by using the two specified dynamic disks.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/create-volume-mirror
platformId: 77e4c2c9-c95c-0793-068a-86be422bae20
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
document_id: a263539d-9aae-31b1-a24f-de9aaa432ad2
document_version_independent_id: 86b0f04c-2373-86c3-80ff-88ca8c4d19e0
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/create-volume-mirror.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/create-volume-mirror
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/create-volume-mirror.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/create-volume-mirror.md
---

# create volume mirror

Creates a volume mirror by using the two specified dynamic disks. After the volume has been created, the focus automatically shifts to the new volume.

## Syntax

```
create volume mirror [size=<n>] disk=<n>,<n>[,<n>,...] [align=<n>] [noerr]
```

### Parameters

| Parameter | Description |
| --- | --- |
| size=`<n>` | Specifies the amount of disk space, in megabytes (MB), that the volume will occupy on each disk. If no size is given, the new volume takes up the remaining free space on the smallest disk and an equal amount of space on each subsequent disk. |
| disk=`<n>`,`<n>`[`,<n>,...`] | Specifies the dynamic disks on which the mirror volume is created. You need two dynamic disks to create a mirror volume. An amount of space that is equal to the size specified with the **size** parameter is allocated on each disk. |
| align=`<n>` | Aligns all volume extents to the closest alignment boundary. This parameter is typically used with hardware RAID logical unit number (LUN) arrays to improve performance. `<n>` is the number of kilobytes (KB) from the beginning of the disk to the closest alignment boundary. |
| noerr | For scripting only. When an error is encountered, DiskPart continues to process commands as if the error did not occur. Without this parameter, an error causes DiskPart to exit with an error. |

## Examples

To create a mirrored volume of 1000 megabytes in size, on disks 1 and 2, type:

```
create volume mirror size=1000 disk=1,2
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [create command](create)