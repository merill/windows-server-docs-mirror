---
title: bitsadmin getowner | Microsoft Learn
description: Reference article for the bitsadmin getowner command, which retrieves the owner of the specified job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-getowner
platformId: 9a41c0b6-2759-56d2-a3d5-159c04f8abb3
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
document_id: 6a677eb5-5297-3d05-ec35-50e6dce5a8bc
document_version_independent_id: 3e884a13-bf77-17d6-0241-3b0544d969ba
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-getowner.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-getowner
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-getowner.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-getowner.md
---

# bitsadmin getowner

Displays the display name or GUID of the owner of the specified job.

## Syntax

```
bitsadmin /getowner <job>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |

## Examples

To display the owner for the job named *myDownloadJob*:

```
bitsadmin /getowner myDownloadJob
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)