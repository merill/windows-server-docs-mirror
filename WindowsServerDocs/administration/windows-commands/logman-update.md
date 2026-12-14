---
title: logman update | Microsoft Learn
description: Reference article for the logman update command, which updates an existing data collector.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/logman-update
platformId: 43e72f0f-9db4-e49d-f855-2874072a39b6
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
document_id: 9639b4e0-2238-1798-2c7d-c08d6bab3e4b
document_version_independent_id: 9b74fcec-3aed-62eb-e4c4-8cac28366892
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/logman-update.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/logman-update
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/logman-update.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/logman-update.md
---

# logman update

Updates an existing data collector.

## Syntax

```
logman update <counter | trace | alert | cfg | api> <[-n] <name>> [options]
```

### Parameters

| Parameter | Description |
| --- | --- |
| [logman update counter](logman-update-counter) | Updates a counter data collector. |
| [logman update alert](logman-update-alert) | Updates an alert data collector. |
| [logman update cfg](logman-update-cfg) | Updates a configuration data collector. |
| [logman update api](logman-update-api) | Updates an API tracing data collector. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [logman command](logman)