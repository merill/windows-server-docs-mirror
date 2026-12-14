---
title: bitsadmin gethttpmethod | Microsoft Learn
description: Reference article for the bitsadmin gethttpmethod command, which gets the HTTP verb to use with the job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-gethttpmethod
platformId: 2c2ff59f-4307-dd73-f74b-279180688ebc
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
ms.date: 2019-03-01T00:00:00Z
document_id: ca4e12b6-c57a-d59c-16b0-a37de118203b
document_version_independent_id: 08c4afa4-0104-3c93-63c2-c0c40907a023
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-gethttpmethod.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-gethttpmethod
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-gethttpmethod.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-gethttpmethod.md
---

# bitsadmin gethttpmethod

Gets the HTTP verb to use with the job.

## Syntax

```
bitsadmin /gethttpmethod <Job>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |

## Examples

To retrieve the HTTP verb to use with the job named *myDownloadJob*:

```
bitsadmin /gethttpmethod myDownloadJob
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)