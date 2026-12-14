---
title: telnet open | Microsoft Learn
description: Reference article for the telnet open command, which connects to a telnet server.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/telnet-open
platformId: ad6451f9-6ba1-7b01-9489-232028b744b2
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
document_id: d8299f51-6913-e8e1-8421-791c179e90cc
document_version_independent_id: c188ec4b-e306-d3b6-2f24-13a99b49b9f9
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/telnet-open.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/telnet-open
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/telnet-open.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/telnet-open.md
---

# telnet open

Connects to a telnet server.

## Syntax

```
o[pen] <hostname> [<port>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<hostname>` | Specifies the computer name or IP address. |
| `[<port>]` | Specifies the TCP port that the telnet server is listening on. The default is TCP port 23. |

## Examples

To connect to a telnet server at *telnet.microsoft.com*, type:

```
o telnet.microsoft.com
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)