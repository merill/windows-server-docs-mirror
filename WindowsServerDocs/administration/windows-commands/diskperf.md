---
title: diskperf | Microsoft Learn
description: Reference article for the diskperf command, which can be used to remotely enable or disable physical or logical disk performance counters on computers running Windows.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/diskperf
platformId: fe2c6d86-205f-03b7-3a09-0540b050f588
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
document_id: 725c6eb4-0ac7-e851-2c61-08abd1690b24
document_version_independent_id: cc7c52c2-4ddb-21df-27eb-8d0f9e406e63
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/diskperf.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/diskperf
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/diskperf.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/diskperf.md
---

# diskperf

The **diskperf** command remotely enables or disables physical or logical disk performance counters on computers running Windows.

## Syntax

```
diskperf [-y[d|v] | -n[d|v]] [\\computername]
```

## Options

| Option | Description |
| --- | --- |
| -y | Starts all disk performance counters when the computer restarts. |
| -yd | Enables disk performance counters for physical drives when the computer restarts. |
| -yv | Enables disk performance counters for logical drives or storage volumes when the computer restarts. |
| -n | Disables all disk performance counters when the computer restarts. |
| -nd | Disable disk performance counters for physical drives when the computer restarts. |
| -nv | Disable disk performance counters for logical drives or storage volumes when the computer restarts. |
| `\\<computername>` | Specifies the name of the computer where you want to enable or disable disk performance counters. |
| -? | Displays context sensitive help. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)