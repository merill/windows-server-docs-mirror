---
title: ftp delete | Microsoft Learn
description: Reference article for the ftp delete command, which deletes files on remote computers.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-delete
platformId: b71a8e6d-b7a1-532f-98f3-45653b784da0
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
document_id: cfa65272-3ebe-e40b-4b11-eb53c7a19433
document_version_independent_id: 082975ee-d8fa-1db3-5322-c04d2d32662b
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-delete.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-delete
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-delete.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-delete.md
---

# ftp delete

Deletes files on remote computers.

## Syntax

```
delete <remotefile>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<remotefile>` | Specifies the file to delete. |

### Examples

To delete the *test.txt* file on the remote computer, type:

```
delete test.txt
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)