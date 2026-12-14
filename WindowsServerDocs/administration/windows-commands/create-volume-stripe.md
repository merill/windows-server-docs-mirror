---
title: create volume stripe | Microsoft Learn
description: Reference article for the create volume stripe command, which creates a striped volume using two or more specified dynamic disks.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/create-volume-stripe
platformId: e7fff6e8-56b6-98a6-d413-96ea5ad1949c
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
document_id: e3437d0e-24d6-9ee3-6688-bcc643bef416
document_version_independent_id: 2ba96dc5-5774-da1c-2877-4b4389db8672
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/create-volume-stripe.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/create-volume-stripe
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/create-volume-stripe.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/create-volume-stripe.md
---

# create volume stripe

Creates a striped volume using two or more specified dynamic disks. After you create the volume, the focus automatically shifts to the new volume.

## Syntax

```
create volume stripe [size=<n>] disk=<n>,<n>[,<n>,...] [align=<n>] [noerr]
```

### Parameters

| Parameter | Description |
| --- | --- |
| size=`<n>` | The amount of disk space, in megabytes (MB), that the volume will occupy on each disk. If no size is given, the new volume takes up the remaining free space on the smallest disk and an equal amount of space on each subsequent disk. |
| disk=`<n>,<n>[,<n>,...]` | The dynamic disks on which the striped volume is created. You need at least two dynamic disks to create a striped volume. An amount of space equal to `size=<n>` is allocated on each disk. |
| align=`<n>` | Aligns all volume extents to the closest alignment boundary. Typically used with hardware RAID Logical Unit Number (LUN) arrays to improve performance. `<n>` is the number of kilobytes (KB) from the beginning of the disk to the closest alignment boundary. |
| noerr | For scripting only. When an error is encountered, DiskPart continues to process commands as if the error did not occur. Without this parameter, an error causes DiskPart to exit with an error code. |

## Examples

To create a striped volume of 1000 megabytes in size, on disks 1 and 2, type:

```
create volume stripe size=1000 disk=1,2
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [create command](create)