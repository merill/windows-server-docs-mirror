---
title: bitsadmin cache and deleteURL | Microsoft Learn
description: Reference article for the bitsadmin cache and deleteURL command, which deletes all cache entries for the given URL.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-cache-and-deleteurl
platformId: e58e0aad-023e-6798-a672-f22932dc5455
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
document_id: af20615d-cc1f-6d4c-1d28-4fe9e334ae3c
document_version_independent_id: a819339d-84fc-350f-344b-7b0686a6a81b
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-cache-and-deleteurl.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-cache-and-deleteurl
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-cache-and-deleteurl.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-cache-and-deleteurl.md
---

# bitsadmin cache and deleteURL

Deletes all cache entries for the given URL.

## Syntax

```
bitsadmin /deleteURL URL
```

### Parameters

| Parameter | Description |
| --- | --- |
| URL | The Uniform Resource Locator that identifies a remote file. |

## Examples

To delete all cache entries for `https://www.contoso.com/en/us/default.aspx`:

```
bitsadmin /deleteURL https://www.contoso.com/en/us/default.aspx
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin cache command](bitsadmin-cache)