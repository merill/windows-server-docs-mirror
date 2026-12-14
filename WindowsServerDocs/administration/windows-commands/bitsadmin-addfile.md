---
title: bitsadmin addfile | Microsoft Learn
description: Reference article for the bitsadmin addfile command, which adds a file to the specified job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-addfile
platformId: 6cbaa544-712a-b34c-a129-98b5dde2c9af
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
document_id: 87b49169-631d-aad1-feb2-fd2ad47c290e
document_version_independent_id: 634c0f81-a439-bd8d-c375-46043667d682
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-addfile.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-addfile
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-addfile.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-addfile.md
---

# bitsadmin addfile

Adds a file to the specified job.

## Syntax

```
bitsadmin /addfile <job> <remoteURL> <localname>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| remoteURL | The URL of the file on the server. |
| localname | The name of the file on the local computer. *Localname* must contain an absolute path to the file. |

## Examples

To add a file to the job:

```
bitsadmin /addfile myDownloadJob http://downloadsrv/10mb.zip c:\10mb.zip
```

Repeat this call for each file to add. If multiple jobs use *myDownloadJob* as their name, you must replace *myDownloadJob* with the job's GUID to uniquely identify the job.

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)