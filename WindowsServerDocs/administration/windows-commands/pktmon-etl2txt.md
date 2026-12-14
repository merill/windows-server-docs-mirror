---
title: pktmon etl2txt | Microsoft Learn
description: Reference article for the pktmon etl2txt command that provides a listing of parameters and what they do.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pktmon-etl2txt
platformId: 4bcd2997-d85d-3be9-7468-0b55af79eb2d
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
document_id: d6fa435b-0ac7-39c4-c128-9e5ba446e2da
document_version_independent_id: 3e2121e5-893c-1310-3b2e-1bdc773e3880
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/pktmon-etl2txt.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/pktmon-etl2txt
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/pktmon-etl2txt.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/pktmon-etl2txt.md
---

# pktmon etl2txt

Convert ETL log file to text format.

## Syntax

```
pktmon etl2txt <file> [--out <name>] [--stats-only] [--timestamp-only] [--metadata]
                      [--tmfpath <path>] [--brief] [--verbose <n>] [--hex]
                      [--no-ethernet] [--vxlan <port>]
```

Where `<file>` is the ETL file to convert.

### Parameters

| **Parameter** | **Description** |
| --- | --- |
| **-o, --out &lt;name&gt;** | Name of the formatted text file. |
| **-s, --stats-only** | Display log file statistical information. |
| **-t, --timestamp-only** | Use timestamp only prefix for events and packets. |
| **-m, --metadata** | Print event metadata, such as logging level and keywords. |
| **-p, --tmfpath &lt;path&gt;** | Path to TMF files for decoding WPP traces. Multiple paths should be separated by semicolons. All WPP traces are skipped when this option is not specified. |

#### Network packet formatting options

| **Parameter** | **Description** |
| --- | --- |
| **-b, --brief** | Use abbreviated packet format. |
| **-v, --verbose &lt;n&gt;** | Verbosity level from 1 to 3. |
| **-x, --hex** | Include hexadecimal format. |
| **-e, --no-ethernet** | Don't print ethernet header. |
| **-l, --vxlan &lt;port&gt;** | Custom VXLAN port. |

## Related links

- [Pktmon](pktmon)
- [Pktmon counters](pktmon-counters)
- [Pktmon etl2pcap](pktmon-etl2pcap)
- [Pktmon filter](pktmon-filter)
- [Pktmon filter add](pktmon-filter-add)
- [Pktmon hex2pkt](pktmon-hex2pkt)
- [Pktmon list](pktmon-list)
- [Pktmon reset](pktmon-reset)
- [Pktmon start](pktmon-start)
- [Pktmon status](pktmon-status)
- [Pktmon unload](pktmon-unload)
- [Packet Monitor overview](/en-us/windows-server/networking/technologies/pktmon/pktmon)