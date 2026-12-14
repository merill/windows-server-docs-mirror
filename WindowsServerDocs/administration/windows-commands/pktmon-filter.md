---
title: pktmon filter | Microsoft Learn
description: Reference article for the pktmon filter command that provides a listing of parameters and what they do.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pktmon-filter
platformId: d92dfb37-c989-1ae0-d22f-0c862910eeb6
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
document_id: 4be8dd43-0bee-1694-15be-404da8c66a82
document_version_independent_id: 60a6bec3-f402-5cdd-971e-84e900e1d5a0
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/pktmon-filter.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/pktmon-filter
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/pktmon-filter.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/pktmon-filter.md
---

# pktmon filter

Pktmon filter allows you to list, add, or remove packet filters.

## Syntax

```
pktmon filter { list | add | remove } [OPTIONS | help]
```

### Parameters

| **Parameter** | **Description** |
| --- | --- |
| **pktmon filter list** | Display active packet filters. |
| **pktmon filter add** | Add a filter to control which packets are reported. |
| **pktmon filter remove** | Remove all packet filters. |

## Related links

- [Pktmon](pktmon)
- [Pktmon counters](pktmon-counters)
- [Pktmon etl2pcap](pktmon-etl2pcap)
- [Pktmon etl2txt](pktmon-etl2txt)
- [Pktmon filter add](pktmon-filter-add)
- [Pktmon hex2pkt](pktmon-hex2pkt)
- [Pktmon list](pktmon-list)
- [Pktmon reset](pktmon-reset)
- [Pktmon start](pktmon-start)
- [Pktmon status](pktmon-status)
- [Pktmon unload](pktmon-unload)
- [Packet Monitor overview](../../networking/technologies/pktmon/pktmon)