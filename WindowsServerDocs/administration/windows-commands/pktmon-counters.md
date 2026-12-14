---
title: pktmon counters | Microsoft Learn
description: Reference article for the pktmon counters command that provides a listing of parameters and what they do.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pktmon-counters
platformId: b8efb43d-4c04-f43b-cb05-ba04c5928153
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
document_id: 97472170-ae80-c8ad-3307-cc2791b576a9
document_version_independent_id: c9fabcf4-8148-9e74-bd6a-58fd5f654cd3
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/pktmon-counters.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/pktmon-counters
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/pktmon-counters.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/pktmon-counters.md
---

# pktmon counters

Pktmon counters allows you to query and display current packet counters from monitored components to confirm the presence of expected traffic and get a high-level view of how the traffic flowed in the machine.

## Syntax

```
pktmon counters [--type { all | flow | drop }] [--include-hidden] [--zero] [--drop-reason] [--live] [--refresh-rate <n>] [--json]
```

### Parameters

| **Parameter** | **Description** |
| --- | --- |
| **-t, --type** | Select which types of counters to show. Supported values are **all** counters (default), **flow** (flows only), or **drop** (drops only). |
| **-z, --zero** | Show counters that are zero in both directions. |
| **-i, --include-hidden** | Show counters from components that are hidden by default. |
| **-r, --drop-reason** | Show the most recent drop reason for each drop counter. |
| **--live** | Automatically refresh the counters. Press **Ctrl+C** to stop. |
| **--refresh-rate &lt;n&gt;** | Number of times to refresh the counters per second, from 1 to 30. Default is 10. |
| **--json** | Output the counters in JSON format. Implies -i and -r. |

## Related links

- [Pktmon](pktmon)
- [Pktmon etl2pcap](pktmon-etl2pcap)
- [Pktmon etl2txt](pktmon-etl2txt)
- [Pktmon filter](pktmon-filter)
- [Pktmon filter add](pktmon-filter-add)
- [Pktmon hex2pkt](pktmon-hex2pkt)
- [Pktmon list](pktmon-list)
- [Pktmon reset](pktmon-reset)
- [Pktmon start](pktmon-start)
- [Pktmon status](pktmon-status)
- [Pktmon unload](pktmon-unload)
- [Packet Monitor overview](../../networking/technologies/pktmon/pktmon)