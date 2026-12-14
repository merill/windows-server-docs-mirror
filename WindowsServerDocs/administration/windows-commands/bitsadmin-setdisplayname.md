---
title: bitsadmin setdisplayname | Microsoft Learn
description: Reference article for the bitsadmin setdisplayname command, which sets the display name of the specified job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-setdisplayname
platformId: c744b500-898c-be80-2490-ac2fdb540bf1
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
document_id: 8e21d4c1-255c-3a1e-95db-2cae7678b3f0
document_version_independent_id: 297eb7d1-0933-cc62-b710-ef3a9da4ce02
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-setdisplayname.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-setdisplayname
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-setdisplayname.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-setdisplayname.md
---

# bitsadmin setdisplayname

Sets the display name for the specified job.

## Syntax

```
bitsadmin /setdisplayname <job> <display_name>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| display\_name | Text used as the displayed name for the specific job. |

## Examples

To set the display name for the job to *myDownloadJob*:

```
bitsadmin /setdisplayname myDownloadJob
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)