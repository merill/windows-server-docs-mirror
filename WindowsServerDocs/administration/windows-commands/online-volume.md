---
title: online volume | Microsoft Learn
description: Reference article for the online volume command, which takes the offline volume to the online state.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/online-volume
platformId: bb3e3207-70c0-bfab-a4ef-60a8f36f50e5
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
document_id: 59566f82-0a29-871f-a60d-de976838cbeb
document_version_independent_id: b284fadd-9c60-cd29-89bb-709af12e7d74
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/online-volume.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/online-volume
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/online-volume.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/online-volume.md
---

# online volume

Takes the offline volume to the online state. This command works on volumes that have failed, are failing, or are in failed redundancy state.

Note

A volume must be selected for the **online volume** command to succeed. Use the [select volume](select-volume) command to select a volume and shift the focus to it.

Important

This command will fails if it's used on a read-only disk.

## Syntax

```
online volume [noerr]
```

### Parameters

| Parameter | Description |
| --- | --- |
| noerr | For scripting only. When an error is encountered, DiskPart continues to process commands as if the error did not occur. Without this parameter, an error causes DiskPart to exit with an error code. |

### Examples

To take the volume with focus online, type:

```
online volume
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)