---
title: bitsadmin cache and delete | Microsoft Learn
description: Reference article for the bitsadmin cache and delete command, which deletes a specific cache entry.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-cache-and-delete
platformId: fc4e73ca-b5f0-2fea-1d2c-8ac29469486a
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
document_id: 03fefc5c-432e-eb6d-17e6-8344eca7ee85
document_version_independent_id: a7f31811-1163-3682-0d94-5cf7fd57601b
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-cache-and-delete.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-cache-and-delete
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-cache-and-delete.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-cache-and-delete.md
---

# bitsadmin cache and delete

Deletes a specific cache entry.

## Syntax

```
bitsadmin /cache /delete recordID
```

### Parameters

| Parameter | Description |
| --- | --- |
| recordID | The GUID associated with the cache entry. |

## Examples

To delete the cache entry with the RecordID of {6511FB02-E195-40A2-B595-E8E2F8F47702}:

```
bitsadmin /cache /delete {6511FB02-E195-40A2-B595-E8E2F8F47702}
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin cache command](bitsadmin-cache)