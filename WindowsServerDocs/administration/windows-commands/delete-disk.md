---
title: delete disk | Microsoft Learn
description: Reference article for the delete disk command, which deletes a missing dynamic disk from the list of disks.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/delete-disk
platformId: 20fb2785-aab7-2ebd-ff59-151f87114ca6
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
document_id: adb64c36-bf46-3cb1-c200-b5cc9cf389b9
document_version_independent_id: 159cb9d7-309d-1326-3607-72c478fa41b6
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/delete-disk.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/delete-disk
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/delete-disk.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/delete-disk.md
---

# delete disk

Deletes a missing dynamic disk from the list of disks.

Note

For detailed instructions about how to use this command, see [Remove a Missing Dynamic Disk](/en-us/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/cc753029%28v=ws.11%29).

## Syntax

```
delete disk [noerr] [override]
```

### Parameters

| Parameter | Description |
| --- | --- |
| noerr | For scripting only. When an error is encountered, DiskPart continues to process commands as if the error did not occur. Without this parameter, an error causes DiskPart to exit with an error code. |
| override | Enables DiskPart to delete all simple volumes on the disk. If the disk contains half of a mirrored volume, the half of the mirror on the disk is deleted. The delete disk override command fails if the disk is a member of a RAID-5 volume. |

## Examples

To delete a missing dynamic disk from the list of disks, type:

```
delete disk
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [delete command](delete)