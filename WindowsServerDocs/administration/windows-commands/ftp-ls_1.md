---
title: ftp ls | Microsoft Learn
description: Reference article for the ftp ls command, which displays an abbreviated list of files and subdirectories from the remote computer.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-ls_1
platformId: 4ab147cf-de53-3832-4351-7055a1dbb4de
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
document_id: 09a2d52d-a875-83fd-427b-f4532b672b69
document_version_independent_id: 4a00f335-531a-d1e6-855f-86c3de393435
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-ls_1.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-ls_1
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-ls_1.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-ls_1.md
---

# ftp ls

Displays an abbreviated list of files and subdirectories from the remote computer.

## Syntax

```
ls [<remotedirectory>] [<localfile>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `[<remotedirectory>]` | Specifies the directory for which you want to see a listing. If no directory is specified, the current working directory on the remote computer is used. |
| `[<localfile>]` | Specifies a local file in which to store the listing. If a local file is not specified, results are displayed on the screen. |

### Examples

To display an abbreviated list of files and subdirectories from the remote computer, type:

```
ls
```

To get an abbreviated directory listing of *dir1* on the remote computer and save it in a local file called *dirlist.txt*, type:

```
ls dir1 dirlist.txt
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)