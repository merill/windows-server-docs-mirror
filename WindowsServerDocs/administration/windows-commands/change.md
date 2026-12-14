---
title: change | Microsoft Learn
description: Reference article for the change command, which changes Remote Desktop Session Host server settings for logons, COM port mappings, and install mode.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/change
platformId: 2476320c-230a-79fe-16de-7fcfb3ec6f68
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
document_id: abb9e315-a65c-ce7b-90ec-2bf534932ce5
document_version_independent_id: d11426b3-4e4d-587e-5d6f-965a44abe157
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/change.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/change
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/change.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/change.md
---

# change

Changes Remote Desktop Session Host server settings for logons, COM port mappings, and install mode.

Note

To find out what's new in the latest version, see [What's New in Remote Desktop Services in Windows Server](/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/dn283323%28v=ws.11%29).

## Syntax

```
change logon
change port
change user
```

### Parameters

| Parameter | Description |
| --- | --- |
| [change logon command](change-logon) | Enables or disables logons from client sessions on an Remote Desktop Session Host server, or displays current logon status. |
| [change port command](change-port) | Lists or changes the COM port mappings to be compatible with MS-DOS applications. |
| [change user command](change-user) | Changes the install mode for the Remote Desktop Session Host server. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Remote Desktop Services (Terminal Services) Command Reference](remote-desktop-services-terminal-services-command-reference)