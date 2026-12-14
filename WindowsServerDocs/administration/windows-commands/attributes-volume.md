---
title: attributes volume | Microsoft Learn
description: Reference article for the attributes volume command, which displays, sets, or clears the attributes of a volume.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/attributes-volume
platformId: 7645ccd5-0f23-fcb5-e71a-e17bab840776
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
document_id: f1d04f2f-5a63-89cf-cfb1-04402e6ee202
document_version_independent_id: a2123510-6feb-f1c5-5d68-6ee0d3e1fecd
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/attributes-volume.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/attributes-volume
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/attributes-volume.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/attributes-volume.md
---

# attributes volume

Displays, sets, or clears the attributes of a volume.

## Syntax

```
attributes volume [{set | clear}] [{hidden | readonly | nodefaultdriveletter | shadowcopy}] [noerr]
```

### Parameters

| Parameter | Description |
| --- | --- |
| set | Sets the specified attribute of the volume with focus. |
| clear | Clears the specified attribute of the volume with focus. |
| readonly | Specifies that the volume is read-only. |
| hidden | Specifies that the volume is hidden. |
| nodefaultdriveletter | Specifies that the volume does not receive a drive letter by default. |
| shadowcopy | Specifies that the volume is a shadow copy volume. |
| noerr | For scripting only. When an error is encountered, DiskPart continues to process commands as if the error did not occur. Without this parameter, an error causes DiskPart to exit with an error code. |

### Remarks

- On basic master boot record (MBR) disks, the **hidden**, **readonly**, and **nodefaultdriveletter** parameters apply to all volumes on the disk.
- On basic GUID partition table (GPT) disks, and on dynamic MBR and gpt disks, the **hidden**, **readonly**, and **nodefaultdriveletter** parameters apply only to the selected volume.
- A volume must be selected for the **attributes volume** command to succeed. Use the **select volume** command to select a volume and shift the focus to it.

## Examples

To display the current attributes on the selected volume, type:

```
attributes volume
```

To set the selected volume as hidden and read-only, type:

```
attributes volume set hidden readonly
```

To remove the hidden and read-only attributes on the selected volume, type:

```
attributes volume clear hidden readonly
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [select volume command](select-volume)