---
title: bitsadmin sethttpmethod | Microsoft Learn
description: Reference article for the bitsadmin sethttpmethod command, which sets the HTTP verb to use.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-sethttpmethod
platformId: 4cd52b8e-8511-c846-60b6-791822cc2a50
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
document_id: 6aae703b-cd31-b781-e862-8177241c8abf
document_version_independent_id: 970866e3-0238-c205-05ee-ea5bd00026fc
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-sethttpmethod.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-sethttpmethod
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-sethttpmethod.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-sethttpmethod.md
---

# bitsadmin sethttpmethod

Sets the HTTP verb to use.

## Syntax

```
bitsadmin /sethttpmethod <job> <httpmethod>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| httpmethod | The HTTP verb to use. For information about available verbs, see [Method Definitions](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html). |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)