---
title: bitsadmin monitor | Microsoft Learn
description: Reference article for the bitsadmin monitor command, which monitors jobs in the transfer queue that are owned by the current user.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-monitor
platformId: 6678c3d9-84ea-d7a8-1833-324e5faa1265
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
document_id: a94bb541-3fde-d53a-0c21-e1bafd56c76a
document_version_independent_id: 996d1f3c-693d-ef55-9e9d-90ac3818197c
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-monitor.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-monitor
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-monitor.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-monitor.md
---

# bitsadmin monitor

Monitors jobs in the transfer queue that are owned by the current user.

## Syntax

```
bitsadmin /monitor [/allusers] [/refresh <seconds>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /allusers | Optional. Monitors jobs for all users. You must have administrator privileges to use this parameter. |
| /refresh | Optional. Refreshes the data at an interval specified by `<seconds>`. The default refresh interval is five seconds. To stop the refresh, press CTRL+C. |

## Examples

To monitor the transfer queue for jobs owned by the current user and refreshes the information every 60 seconds.

```
bitsadmin /monitor /refresh 60
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)