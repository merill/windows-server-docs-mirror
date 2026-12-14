---
title: query commands | Microsoft Learn
description: Reference article for the query commands, which displays information about processes, sessions, and Remote Desktop Session Host servers.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/query
platformId: bff1f23e-0e67-49bf-5be8-abe9f5cfc5fd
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
document_id: bdd5fe77-ea0e-0f44-2884-ee8699c6520e
document_version_independent_id: 478e738b-680f-038c-636c-4956dc42598f
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/query.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/query
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/query.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/query.md
---

# query commands

Displays information about processes, sessions, and Remote Desktop Session Host servers. To find out what's new in the latest version, see [What's New in Remote Desktop Services in Windows Server](/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/dn283323%28v=ws.11%29).

## Syntax

```
query process
query session
query termserver
query user
```

### Parameters

| Parameter | Description |
| --- | --- |
| [query process](query-process) | Displays information about processes running on an Remote Desktop Session Host server. |
| [query session](query-session) | Displays information about sessions on a Remote Desktop Session Host server. |
| [query termserver](query-termserver) | Displays a list of all Remote Desktop Session Host servers on the network. |
| [query user](query-user) | Displays information about user sessions on a Remote Desktop Session Host server. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Remote Desktop Services (Terminal Services) Command Reference](remote-desktop-services-terminal-services-command-reference)