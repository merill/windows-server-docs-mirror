---
title: ftp type | Microsoft Learn
description: Reference article for the ftp type command, which sets or displays the file transfer type.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-type
platformId: 1fcae469-e734-e401-aad4-03317846888a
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
document_id: be1478a7-985e-b066-860a-fea89a929395
document_version_independent_id: 8487d72a-f8b8-ce0f-edf3-c8f2e4cb1187
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-type.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-type
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-type.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-type.md
---

# ftp type

Sets or displays the file transfer type. The **ftp** command supports both ASCII (default) and binary image file transfer types:

- We recommend using ASCII when transferring text files. In ASCII mode, character conversions to and from the network standard character set are performed. For example, end-of-line characters are converted as necessary, based on the target operating system.
- We recommend using binary when transferring executable files. In binary mode, files are transferred in one-byte units.

## Syntax

```
type [<typename>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `[<typename>]` | Specifies the file transfer type. If you don't specify this parameter, the current type is displayed. |

### Examples

To set the file transfer type to ASCII, type:

```
type ascii
```

To set the transfer file type to binary, type:

```
type binary
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)