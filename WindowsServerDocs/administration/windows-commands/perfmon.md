---
title: perfmon | Microsoft Learn
description: Reference article for the perfmon command, which starts the Windows Reliability and Performance Monitor in a specific standalone mode.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/perfmon
platformId: ea374467-4cbc-5af6-11d0-f10742096889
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
ms.date: 2018-07-25T00:00:00Z
document_id: 2965254e-56e1-da6a-879f-f0b7571f1e57
document_version_independent_id: 4287349e-d78d-3d92-1d9f-494217c2be5e
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/perfmon.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/perfmon
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/perfmon.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/perfmon.md
---

# perfmon

Start Windows Reliability and Performance Monitor in a specific standalone mode.

## Syntax

```
perfmon </res|report|rel|sys>
```

### Parameters

| Parameter | Description |
| --- | --- |
| /res | Starts the Resource View. |
| /report | Starts the System Diagnostics Data Collector Set and displays a report of the results. |
| /rel | Starts the Reliability Monitor. |
| /sys | Starts the Performance Monitor. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Windows Performance Monitor](/en-us/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/cc749154%28v%3dws.11%29)