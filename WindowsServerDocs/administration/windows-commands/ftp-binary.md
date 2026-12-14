---
title: ftp binary | Microsoft Learn
description: Reference article for the ftp binary command, which sets the file transfer type to binary.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-binary
platformId: 60f22ab8-5f99-72e5-e90a-c9d5f9737c33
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
document_id: c3c5fe77-919e-b5d3-9958-e13e0c42e238
document_version_independent_id: 8bf29069-f08a-bc17-d66d-69dc330c9c79
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-binary.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-binary
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-binary.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-binary.md
---

# ftp binary

Sets the file transfer type to binary. The **ftp** command supports both ASCII (default) and binary image file transfer types, but we recommend using binary when transferring executable files. In binary mode, files are transferred in one-byte units.

## Syntax

```
binary
```

### Examples

To set the file transfer type to binary, type:

```
binary
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [ftp ascii command](ftp-ascii)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)