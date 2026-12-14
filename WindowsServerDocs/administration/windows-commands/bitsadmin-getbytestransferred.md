---
title: bitsadmin getbytestransferred | Microsoft Learn
description: Reference article for the bitsadmin getbytestransferred command, which retrieves the number of bytes transferred for the specified job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-getbytestransferred
platformId: d836c096-ee81-1b68-5a00-d686e893089b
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
document_id: 69c0e41c-7db5-3a69-90f4-f15a941b849e
document_version_independent_id: 80ffc752-2eea-8a8a-97e3-f3d34d87c756
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-getbytestransferred.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-getbytestransferred
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-getbytestransferred.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-getbytestransferred.md
---

# bitsadmin getbytestransferred

Retrieves the number of bytes transferred for the specified job.

## Syntax

```
bitsadmin /getbytestransferred <job>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |

## Examples

To retrieve the number of bytes transferred for the job named *myDownloadJob*:

```
bitsadmin /getbytestransferred myDownloadJob
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)