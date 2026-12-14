---
title: pktmon list | Microsoft Learn
description: Reference article for the pktmon list command that provides a listing of parameters and what they do.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pktmon-list
platformId: e3c322d9-eedd-8aa7-98f6-fbfdada1e9b3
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
author: robinharwood
ms.author: roharwoo
ms.date: 2021-06-24T00:00:00Z
document_id: bf4406c6-6ade-ae83-7da5-59bf5774acef
document_version_independent_id: 89333e3d-5e6f-7891-1816-b7e29e006087
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/pktmon-list.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/pktmon-list
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/pktmon-list.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/pktmon-list.md
---

# pktmon list

Lists all active networking components that can be monitored, allowing you to examine the networking stack layout. The command shows networking components (drivers) arranged by adapters bindings.

## Syntax

```
pktmon list [--all] [--include-hidden] [--json]
```

### Parameters

| **Parameter** | **Description** |
| --- | --- |
| **-a, --all** | Show all component types. Only network adapters are displayed by default. |
| **-i, --include-hidden** | Show components that are hidden by default. |
| **--json** | Output the list in JSON format. Implies -i and -a. |

## Related links

- [Pktmon](pktmon)
- [Pktmon counters](pktmon-counters)
- [Pktmon etl2pcap](pktmon-etl2pcap)
- [Pktmon etl2txt](pktmon-etl2txt)
- [Pktmon filter](pktmon-filter)
- [Pktmon filter add](pktmon-filter-add)
- [Pktmon hex2pkt](pktmon-hex2pkt)
- [Pktmon reset](pktmon-reset)
- [Pktmon start](pktmon-start)
- [Pktmon status](pktmon-status)
- [Pktmon unload](pktmon-unload)
- [Packet Monitor overview](../../networking/technologies/pktmon/pktmon)