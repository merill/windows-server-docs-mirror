---
title: bitsadmin getnotifyflags | Microsoft Learn
description: Reference article for the bitsadmin getnotifyflags command, which retrieves the notification flags for the specified job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-getnotifyflags
platformId: ca28603b-7dc1-76ab-9514-4e407019975e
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
document_id: b70050e9-4843-c800-9606-183fe36a9eb9
document_version_independent_id: 84860842-b93f-7b79-7207-fd9a631fb265
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-getnotifyflags.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-getnotifyflags
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-getnotifyflags.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-getnotifyflags.md
---

# bitsadmin getnotifyflags

Retrieves the notification flags for the specified job.

## Syntax

```
bitsadmin /getnotifyflags <job>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |

## Remarks

The job can contain one or more of the following notification flags:

| Flag | Description |
| --- | --- |
| 0x001 | Generate an event when all files in the job have been transferred. |
| 0x002 | Generate an event when an error occurs. |
| 0x004 | Disable notifications. |
| 0x008 | Generate an event when the job is modified or transfer progress is made. |

## Examples

To retrieve the notify flags for the job named *myDownloadJob*:

```
bitsadmin /getnotifyflags myDownloadJob
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)