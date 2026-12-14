---
title: bitsadmin setpriority | Microsoft Learn
description: Reference article for the bitsadmin setpriority command, which sets the priority of the specified job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-setpriority
platformId: f9bcd772-6383-7ce3-f909-e0bc9b6180cd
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
document_id: 62d258e4-e259-103e-1889-421473fb3ae8
document_version_independent_id: fe7fd2a7-39c5-e143-8223-aa8614be66fd
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-setpriority.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-setpriority
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-setpriority.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-setpriority.md
---

# bitsadmin setpriority

Sets the priority of the specified job.

## Syntax

```
bitsadmin /setpriority <job> <priority>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| priority | Sets the priority of the job, including:<br>- FOREGROUND<br>- HIGH<br>- NORMAL<br>- LOW |

## Examples

To set the priority for the job named *myDownloadJob* to normal:

```
bitsadmin /setpriority myDownloadJob NORMAL
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)