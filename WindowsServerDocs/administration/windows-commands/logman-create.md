---
title: logman create | Microsoft Learn
description: Reference article for the logman create command, which creates a counter, trace, configuration data collector, or API.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/logman-create
platformId: fc2bd9af-690f-4da9-f4b1-0d87b6b5e496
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
document_id: 425f737c-9181-eb82-8363-cca3e11b9557
document_version_independent_id: b695f37c-7a34-bd71-a6b9-8b2f7420f79b
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/logman-create.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/logman-create
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/logman-create.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/logman-create.md
---

# logman create

Creates a counter, trace, configuration data collector, or API.

## Syntax

```
logman create <counter | trace | alert | cfg | api> <[-n] <name>> [options]
```

### Parameters

| Parameter | Description |
| --- | --- |
| [logman create counter](logman-create-counter) | Creates a counter data collector. |
| [logman create trace](logman-create-trace) | Creates a trace data collector. |
| [logman create alert](logman-create-alert) | Creates an alert data collector. |
| [logman create cfg](logman-create-cfg) | Creates a configuration data collector. |
| [logman create api](logman-create-api) | Creates an API tracing data collector. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [logman command](logman)