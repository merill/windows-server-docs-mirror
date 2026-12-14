---
title: bitsadmin setcustomheaders | Microsoft Learn
description: Reference article for the bitsadmin setcustomheaders command, which adds a custom HTTP header to a GET request.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-setcustomheaders
platformId: 752d2f1d-603c-9b45-f7ea-8ad697dcbbef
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
document_id: 4f9e7e44-2d21-a872-a923-ffe88562925c
document_version_independent_id: 355e7b33-0798-0107-4ee4-0252b470bfa3
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-setcustomheaders.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-setcustomheaders
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-setcustomheaders.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-setcustomheaders.md
---

# bitsadmin setcustomheaders

Add a custom HTTP header to a GET request sent to an HTTP server. For more information about GET requests, see [Method Definitions](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html#sec9.3) and [Header Field Definitions](https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html).

## Syntax

```
bitsadmin /setcustomheaders <job> <header1> <header2> <...>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| `<header1> <header2>` and so on | The custom headers for the job. |

## Examples

To add a custom HTTP header for the job named *myDownloadJob*:

```
bitsadmin /setcustomheaders myDownloadJob accept-encoding:deflate/gzip
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)