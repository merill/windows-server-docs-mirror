---
title: ftp quote | Microsoft Learn
description: Reference article for the ftp quote command, which sends verbatim arguments to the remote ftp server.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-quote
platformId: 59d049d8-be18-0ae8-88b7-519671cbfb05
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
document_id: bf624e9e-8e45-745c-8950-814d6e14f5f7
document_version_independent_id: 85d66a68-0c39-18f8-72c3-8af082618485
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-quote.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-quote
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-quote.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-quote.md
---

# ftp quote

Sends verbatim arguments to the remote ftp server. A single ftp reply code is returned.

Note

This command is the same as the [ftp literal command](ftp-literal_1).

## Syntax

```
quote <argument>[ ]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<argument>` | Specifies the argument to send to the ftp server. |

### Examples

To send a **quit** command to the remote ftp server, type:

```
quote quit
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [ftp literal command](ftp-literal_1)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)