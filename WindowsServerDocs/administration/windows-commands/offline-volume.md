---
title: offline volume | Microsoft Learn
description: Reference article for the offline volume command, which takes the online volume with focus to the offline state.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/offline-volume
platformId: 8c5138d6-4be6-de7b-fb8c-3127c15a6c1b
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
document_id: a0f3c985-57b5-abfd-1d2a-6ce20e47cdff
document_version_independent_id: c0eb87be-98c2-27dd-4a28-22752b13fad8
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/offline-volume.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/offline-volume
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/offline-volume.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/offline-volume.md
---

# offline volume

Takes the online volume with focus to the offline state.

Note

A volume must be selected for the **offline volume** command to succeed. Use the [select volume](select-volume) command to select a disk and shift the focus to it.

## Syntax

```
offline volume [noerr]
```

### Parameters

| Parameter | Description |
| --- | --- |
| noerr | For scripting only. When an error is encountered, DiskPart continues to process commands as if the error did not occur. Without this parameter, an error causes DiskPart to exit with an error code. |

### Examples

To take the disk with focus offline, type:

```
offline volume
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)