---
title: bitsadmin util and getieproxy | Microsoft Learn
description: Reference article for the bitsadmin util and getieproxy command, which retrieves the proxy usage for the given service account.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-util-and-getieproxy
platformId: cce76975-d14c-934f-acbb-c14c51525ace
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
document_id: e2ccc5ba-d91d-1913-77e1-f81e70cd4d3f
document_version_independent_id: aa3f8b50-b35d-54b6-f30c-33606bcc5d44
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-util-and-getieproxy.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-util-and-getieproxy
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-util-and-getieproxy.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-util-and-getieproxy.md
---

# bitsadmin util and getieproxy

Retrieves the proxy usage for the given service account. This command shows the value for each proxy usage, not just the proxy usage you specified for the service account. For details about setting the proxy usage for specific service accounts, see the [bitsadmin util and setieproxy](bitsadmin-util-and-setieproxy) command.

## Syntax

```
bitsadmin /util /getieproxy <account> [/conn <connectionname>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| account | Specifies the service account whose proxy settings you want to retrieve. Possible values include:<br>- LOCALSYSTEM<br>- NETWORKSERVICE<br>- LOCALSERVICE. |
| connectionname | Optional. Used with the **/conn** parameter to specify which modem connection to use. If you don't specify the **/conn** parameter, BITS uses the LAN connection. |

## Examples

To display the proxy usage for the NETWORK SERVICE account:

```
bitsadmin /util /getieproxy NETWORKSERVICE
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin util command](bitsadmin-util)
- [bitsadmin command](bitsadmin)