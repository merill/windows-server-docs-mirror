---
title: detach vdisk | Microsoft Learn
description: Reference article for the detach vdisk command, which stops the selected virtual hard disk (VHD) from appearing as a local hard disk drive on the host computer.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/detach-vdisk
platformId: cb0997dc-8978-a838-2f68-078750117859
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
document_id: 34149742-26fb-78b3-b92c-6ce64d10fbb5
document_version_independent_id: 7947b120-3fc8-dee8-2984-f2f142bc1d17
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/detach-vdisk.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/detach-vdisk
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/detach-vdisk.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/detach-vdisk.md
---

# detach vdisk

Stops the selected virtual hard disk (VHD) from appearing as a local hard disk drive on the host computer. When a VHD is detached, you can copy it to other locations. Before you begin, you must select a VHD for this operation to succeed. Use the [select vdisk](select-vdisk) command to select a VHD and shift the focus to it.

## Syntax

```
detach vdisk [noerr]
```

### Parameters

| Parameter | Description |
| --- | --- |
| noerr | For scripting only. When an error is encountered, DiskPart continues to process commands as if the error did not occur. Without this parameter, an error causes DiskPart to exit with an error code. |

## Examples

To detach the selected VHD, type:

```
detach vdisk
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [attach vdisk command](attach-vdisk)
- [compact vdisk command](compact-vdisk)
- [detail vdisk command](detail-vdisk)
- [expand vdisk command](expand-vdisk)
- [Merge vdisk command](merge-vdisk)
- [select vdisk command](select-vdisk)
- [list command](list)