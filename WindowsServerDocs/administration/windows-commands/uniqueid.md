---
title: uniqueid | Microsoft Learn
description: Reference article for uniqueid, which displays or sets the GUID partition table (GPT) identifier or master boot record (MBR) signature for the disk with focus.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/uniqueid
platformId: bc085828-684c-e674-1132-d2715ec7e353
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
document_id: 055d33b3-3335-f15a-cae0-941ff7936a69
document_version_independent_id: 24fe98c0-0183-69bd-cbb1-245e888f8aa2
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/uniqueid.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/uniqueid
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/uniqueid.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/uniqueid.md
---

# uniqueid

Displays or sets the GUID partition table (GPT) identifier or master boot record (MBR) signature for the basic or dynamic disk with focus. A basic or dynamic disk must be selected for this operation to succeed. Use the [select disk command](select-disk) to select a disk and shift the focus to it.

## Syntax

```
uniqueid disk [id={<dword> | <GUID>}] [noerr]
```

### Parameters

| Parameter | Description |
| --- | --- |
| id=`{<dword> | <GUID>}` | For MBR disks, this parameter specifies a 4-byte (DWORD) value in hexadecimal form for the signature. For GPT disks, this parameter specifies a GUID for the identifier. |
| noerr | For scripting only. When an error occurs, DiskPart continues to process commands as if the error didn't occur. Without this parameter, an error causes DiskPart to exit with an error code. |

## Examples

To display the signature of the MBR disk with focus, type:

```
uniqueid disk
```

To set the signature of the MBR disk with focus to the DWORD value *5f1b2c36*, type:

```
uniqueid disk id=5f1b2c36
```

To set the identifier of the GPT disk with focus to the GUID value baf784e7-6bbd-4cfb-aaac-e86c96e166ee, type:

```
uniqueid disk id=baf784e7-6bbd-4cfb-aaac-e86c96e166ee
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [select disk command](select-disk)