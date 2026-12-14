---
title: delete volume | Microsoft Learn
description: Reference article for the delete volume command, which deletes the selected volume.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/delete-volume
platformId: 0e2ed5c9-784d-6b7c-4e1a-56bdc002fa6c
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
document_id: 43bcce66-0bb6-b0e0-3175-3965daed9da6
document_version_independent_id: 0305c1b6-bdb1-6716-bd10-3da543f65834
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/delete-volume.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/delete-volume
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/delete-volume.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/delete-volume.md
---

# delete volume

Deletes the selected volume. Before you begin, you must select a volume for this operation to succeed. Use the [select volume](select-volume) command to select a volume and shift the focus to it.

Important

You can't delete the system volume, boot volume, or any volume that contains the active paging file or crash dump (memory dump).

## Syntax

```
delete volume [noerr]
```

### Parameters

| Parameter | Description |
| --- | --- |
| noerr | For scripting only. When an error is encountered, DiskPart continues to process commands as if the error did not occur. Without this parameter, an error causes DiskPart to exit with an error code. |

## Examples

To delete the volume with focus, type:

```
delete volume
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [select volume](select-volume)
- [delete command](delete)