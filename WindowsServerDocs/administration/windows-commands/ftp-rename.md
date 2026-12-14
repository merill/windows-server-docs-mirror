---
title: ftp rename | Microsoft Learn
description: Reference article for the ftp rename command, which renames remote files.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-rename
platformId: a14b3651-49b2-94c5-d8d8-281d109f8073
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
document_id: 8c286e68-9c20-3aa3-e8a7-43f6d9a88685
document_version_independent_id: b9a33b16-5b65-72b1-144b-ea6d78024a58
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-rename.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-rename
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-rename.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-rename.md
---

# ftp rename

Renames remote files.

## Syntax

```
rename <filename> <newfilename>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<filename>` | Specifies the file that you want to rename. |
| `<newfilename>` | Specifies the new file name. |

### Examples

To rename the remote file *example.txt* to *example1.txt*, type:

```
rename example.txt example1.txt
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)