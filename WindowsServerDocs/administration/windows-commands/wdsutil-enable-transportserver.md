---
title: wdsutil enable-transportserver | Microsoft Learn
description: Reference article for the wdsutil enable-transportserver command, which enables all services for the Transport Server.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wdsutil-enable-transportserver
platformId: 208ec3d3-65ec-e51b-71e1-5779239a13e7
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
document_id: 71a24b61-531d-bb70-4bbb-5e3bc51cbb13
document_version_independent_id: 7ff168a7-5271-bbca-21ef-2cd3eb78185c
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/wdsutil-enable-transportserver.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/wdsutil-enable-transportserver
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/wdsutil-enable-transportserver.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/wdsutil-enable-transportserver.md
---

# wdsutil enable-transportserver

Enables all services for the Transport Server.

## Syntax

```
wdsutil [options] /Enable-TransportServer [/Server:<Servername>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| [/Server:`<Servername>`] | Specifies the name of the server. This can be the NetBIOS name or the fully qualified domain name (FQDN). If no server name is specified, the local server is used. |

## Examples

To enable the services on the server, type either:

```
wdsutil /Enable-TransportServer
```

```
wdsutil /verbose /Enable-TransportServer /Server:MyWDSServer
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [wdsutil disable-transportserver command](wdsutil-disable-transportserver)
- [wdsutil get-transportserver command](wdsutil-get-transportserver)
- [wdsutil set-transportserver command](wdsutil-set-transportserver)
- [wdsutil start-transportserver command](wdsutil-start-transportserver)
- [wdsutil stop-transportserver command](wdsutil-stop-transportserver)
- [Windows Deployment Services cmdlets](/en-us/powershell/module/wds)