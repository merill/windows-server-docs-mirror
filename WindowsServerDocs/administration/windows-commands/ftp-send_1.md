---
title: ftp send | Microsoft Learn
description: Reference article for the ftp send command, which copies a local file to the remote computer using the current file transfer type.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-send_1
platformId: 47e64c62-b38b-2f18-c031-5c9bba8e377c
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
document_id: ccfd3104-f1b1-5e53-79ff-89f05ff88956
document_version_independent_id: a47f9e7e-5a91-9db0-624a-b2a9cff9a138
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-send_1.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-send_1
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-send_1.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-send_1.md
---

# ftp send

Copies a local file to the remote computer using the current file transfer type.

Note

This command is the same as the [ftp put command](ftp-put).

## Syntax

```
send <localfile> [<remotefile>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<localfile>` | Specifies the local file to copy. |
| `<remotefile>` | Specifies the name to use on the remote computer. If you don't specify a *remotefile*, the file will get the *localfile* name. |

### Examples

To copy the local file *test.txt* and name it *test1.txt* on the remote computer, type:

```
send test.txt test1.txt
```

To copy the local file *program.exe* to the remote computer, type:

```
send program.exe
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)