---
title: ftp remotehelp | Microsoft Learn
description: Reference article for the ftp remotehelp command, which displays help for remote commands.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-remotehelp_1
platformId: ac9cd34a-219e-1690-6e73-3ba042d67523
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
document_id: dc98c4a7-ef56-1b3a-70b2-f29403bab6a4
document_version_independent_id: e02c354d-0b4a-6a65-91bd-348507b5e6d3
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-remotehelp_1.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-remotehelp_1
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-remotehelp_1.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-remotehelp_1.md
---

# ftp remotehelp

Displays help for remote commands.

## Syntax

```
remotehelp [<command>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `[<command>]` | Specifies the name of the command about which you want help. If `<command>` isn't specified, this command displays a list of all remote commands. You can also run remote commands using [ftp quote](ftp-quote) or [ftp literal](ftp-literal_1). |

### Examples

To display a list of remote commands, type:

```
remotehelp
```

To display the syntax for the *feat* remote command, type:

```
remotehelp feat
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [ftp quote](ftp-quote)
- [ftp literal](ftp-literal_1)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)