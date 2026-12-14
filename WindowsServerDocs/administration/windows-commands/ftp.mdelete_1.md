---
title: ftp mdelete | Microsoft Learn
description: Reference article for the ftp mdelete command, which deletes files on the remote computer.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp.mdelete_1
platformId: c45f4405-1844-2226-80e0-f5a53f4fc335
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
document_id: 11119149-a0ab-6ef4-d69a-3b01a360c4b8
document_version_independent_id: d279ecd3-6522-9ba0-8a3a-a32271d9e9c3
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp.mdelete_1.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp.mdelete_1
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp.mdelete_1.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp.mdelete_1.md
---

# ftp mdelete

Deletes files on the remote computer.

## Syntax

```
mdelete <remotefile>[...]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<remotefile>` | Specifies the remote file to delete. |

### Examples

To delete remote files *a.exe* and *b.exe*, type:

```
mdelete a.exe b.exe
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)