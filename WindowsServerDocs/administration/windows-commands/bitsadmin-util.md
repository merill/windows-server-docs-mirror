---
title: bitsadmin util | Microsoft Learn
description: Reference article for the bitsadmin util command, which lists the Util switches.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-util
platformId: e191d027-c6d5-eb5c-7ca0-84be25497e3b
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
document_id: 7537b624-95b2-6b3b-8c8d-9b20f1897331
document_version_independent_id: 0924c9d7-1df5-f70d-c867-a1cda4ca5984
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-util.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-util
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-util.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-util.md
---

# bitsadmin util

Lists the **/util** switches.

Lists the **util** switches.

## Syntax

```
bitsadmin /util /help
bitsadmin /util /getieproxy
bitsadmin /util /repairservice
bitsadmin /util /setieproxy
bitsadmin /util /version
```

### Parameters

| Parameter | Description |
| --- | --- |
| [bitsadmin util and help](bitsadmin-util-and-help) | Displays the command-line usage for the /Util switches. You can also specify /?. |
| [bitsadmin util and getieproxy](bitsadmin-util-and-getieproxy) | Retrieves the proxy usage for the given service account. |
| [bitsadmin util and repairservice](bitsadmin-util-and-repairservice) | Repairs known issues with BITS service. |
| [bitsadmin util and setieproxy](bitsadmin-util-and-setieproxy) | Specifies proxy settings to use when transferring files using a service account. |
| [bitsadmin util and version](bitsadmin-util-and-version) | Displays the version of the BITS service. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)