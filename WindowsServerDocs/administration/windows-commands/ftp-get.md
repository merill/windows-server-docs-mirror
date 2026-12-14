---
title: ftp get | Microsoft Learn
description: Reference article for the ftp get command, which copies a remote file to the local computer using the current file transfer type.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-get
platformId: 79971dce-802b-142f-1b99-f2b5a9ec5ed5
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
document_id: 14889afe-2fef-e81b-40ff-d6f9cffaedc7
document_version_independent_id: 950226aa-699d-29ce-bbd4-15c0f7cbe5b4
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-get.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-get
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-get.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-get.md
---

# ftp get

Copies a remote file to the local computer using the current file transfer type.

Note

This command is the same as the [ftp recv command](ftp-recv).

## Syntax

```
get <remotefile> [<localfile>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<remotefile>` | Specifies the remote file to copy. |
| `[<localfile>]` | Specifies the name of the file to use on the local computer. If *localfile* isn't specified, the file is given the name of the *remotefile*. |

### Examples

To copy *test.txt* to the local computer using the current file transfer, type:

```
get test.txt
```

To copy *test.txt* to the local computer as *test1.txt* using the current file transfer, type:

```
get test.txt test1.txt
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [ftp recv command](ftp-recv)
- [ftp ascii command](ftp-ascii)
- [ftp binary command](ftp-binary)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)