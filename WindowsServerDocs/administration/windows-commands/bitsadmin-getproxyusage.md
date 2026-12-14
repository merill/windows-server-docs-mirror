---
title: bitsadmin getproxyusage | Microsoft Learn
description: Reference article for the bitsadmin getproxyusage command, which retrieves the proxy usage setting for the specified job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-getproxyusage
platformId: f524a79a-0a27-c1b1-5e90-0ac93a787dae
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
document_id: 8d47d129-23cb-4aa2-0ba1-37dbbc768d2d
document_version_independent_id: 0d8e5984-4595-663b-dd21-7b6f5ca0ae15
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-getproxyusage.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-getproxyusage
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-getproxyusage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-getproxyusage.md
---

# bitsadmin getproxyusage

Retrieves the proxy usage setting for the specified job.

## Syntax

```
bitsadmin /getproxyusage <job>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |

#### Output

The returned proxy usage values can be:

- **Preconfig** - Use the owner's Internet Explorer defaults.
- **No\_Proxy** - Don't use a proxy server.
- **Override** - Use an explicit proxy list.
- **Autodetect** - Automatically detect the proxy settings.

## Examples

To retrieve the proxy usage for the job named *myDownloadJob*:

```
bitsadmin /getproxyusage myDownloadJob
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)