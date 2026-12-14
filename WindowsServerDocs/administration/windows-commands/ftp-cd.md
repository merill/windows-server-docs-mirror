---
title: ftp cd | Microsoft Learn
description: Reference article for the ftp cd command, which changes the working directory on the remote computer.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-cd
platformId: 3503c0ec-5d7f-ba01-d72e-3beff2122317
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
document_id: 654729c7-9556-e22a-c857-719630c5538b
document_version_independent_id: ad5301db-db65-9c11-be8e-9c9267e7b1a9
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-cd.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-cd
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-cd.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-cd.md
---

# ftp cd

Changes the working directory on the remote computer.

## Syntax

```
cd <remotedirectory>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<remotedirectory>` | Specifies the directory on the remote computer to which you want to change. |

### Examples

To change the directory on the remote computer to *Docs*, type:

```
cd Docs
```

To change the directory on the remote computer to *May Videos*, type:

```
cd  May Videos
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)