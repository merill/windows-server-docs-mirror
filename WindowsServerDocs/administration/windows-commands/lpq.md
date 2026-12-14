---
title: lpq | Microsoft Learn
description: Reference article for the lpq command, which displays the status of a print queue on a computer running Line printer Daemon (LPD).
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/lpq
platformId: 650787f9-3bb7-0ed0-79d6-15d4bd7f4093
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
document_id: c038b178-f316-07a0-2409-ff83b677349e
document_version_independent_id: 480596b1-8f78-0473-b55c-35324495a3c1
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/lpq.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/lpq
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/lpq.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/lpq.md
---

# lpq

Displays the status of a print queue on a computer running Line printer Daemon (LPD).

## Syntax

```
lpq -S <servername> -P <printername> [-l]
```

### Parameters

| Parameter | Description |
| --- | --- |
| -S `<servername>` | Specifies (by name or IP address) the computer or printer sharing device that hosts the LPD print queue with a status that you want to display. This parameter is required and must be capitalized. |
| -P `<Printername>` | Specifies (by name) the printer for the print queue with a status that you want to display. This parameter is required and must be capitalized. |
| -l | Specifies that you want to display details about the status of the print queue. |
| /? | Displays help at the command prompt. |

### Examples

To display the status of the *Laserprinter1* printer queue on an LPD host at *10.0.0.45*, type:

```
lpq -S 10.0.0.45 -P Laserprinter1
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Print Command Reference](print-command-reference)