---
title: ftp literal | Microsoft Learn
description: Reference article for the ftp literal command, which sends verbatim arguments to the remote ftp server.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-literal_1
platformId: ddff19fd-349f-c51c-a627-c31b9cc7130f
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
document_id: 47dd630f-7bdc-0c56-8b56-9373060d5e0c
document_version_independent_id: 51696bd0-6b9f-e5d0-1d42-c2b09b974192
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-literal_1.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-literal_1
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-literal_1.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-literal_1.md
---

# ftp literal

Sends verbatim arguments to the remote ftp server. A single ftp reply code is returned.

Note

This command is the same as the [ftp quote command](ftp-quote).

## Syntax

```
literal <argument> [ ]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<argument>` | Specifies the argument to send to the ftp server. |

### Examples

To send a **quit** command to the remote ftp server, type:

```
literal quit
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [ftp quote command](ftp-quote)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)