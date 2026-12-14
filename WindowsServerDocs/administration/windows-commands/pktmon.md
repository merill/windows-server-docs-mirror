---
title: pktmon | Microsoft Learn
description: Reference article for the pktmon network diagnostics tool for Windows that can be used for packet capture, packet drop detection, packet filtering, and counting.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pktmon
platformId: 6899a1f4-4e5c-a214-31b6-f17facd92534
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
document_id: a9c15e33-a48b-b001-09df-0e321cad3ec4
document_version_independent_id: 396ae80e-250b-ea6c-7c7e-f908bb157285
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/pktmon.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/pktmon
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/pktmon.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/pktmon.md
---

# pktmon

Packet Monitor (Pktmon) is an in-box, cross-component network diagnostics tool for Windows. It can be used for advanced packet capture and event collection, drop detection, filtering, and counting. Pktmon is especially helpful in virtualization scenarios such as container networking and SDN, because it provides visibility within the networking stack.

## Syntax

```
pktmon { filter | list | start | stop | status | unload | counters | reset | etl2txt | etl2pcap | hex2pkt | help } [options]
```

### Commands

| **Command** | **Description** |
| --- | --- |
| [pktmon filter](pktmon-filter) | Manage packet filters. |
| [pktmon list](pktmon-list) | List packet processing components. |
| [pktmon start](pktmon-start) | Start packet capture and event collection. |
| pktmon stop | Stop data collection. |
| pktmon status | Query current status. |
| [pktmon unload](pktmon-unload) | Unload PktMon driver. |
| [pktmon counters](pktmon-counters) | Display current packet counters. |
| [pktmon reset](pktmon-reset) | Reset packet counters to zero. |
| [pktmon etl2txt](pktmon-format) | Convert log file to text format. |
| [pktmon etl2pcap](pktmon-pcapng) | Convert log file to pcapng format. |
| pktmon hex2pkt | Decode packet in hexadecimal format. |
| pktmon help | Show help text for specific command. |

## Related links

- [Packet Monitor overview](../../networking/technologies/pktmon/pktmon)
- [Pktmon support for Microsoft Network Monitor (Netmon)](../../networking/technologies/pktmon/pktmon-netmon-support)