---
title: bitsadmin peercaching and setconfigurationflags | Microsoft Learn
description: Reference article for the bitsadmin peercaching and setconfigurationflags command, which sets the configuration flags that determine if the computer can serve content to peers and if it can download content from peers.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-peercaching-and-setconfigurationflags
platformId: 06af1e5e-bd46-879b-cffd-5886b8985be4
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
document_id: d4aa125f-5137-58f5-1673-6c2a0647f768
document_version_independent_id: 57a37a68-b8c1-0dc7-41d1-e5fc05c40512
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-peercaching-and-setconfigurationflags.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-peercaching-and-setconfigurationflags
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-peercaching-and-setconfigurationflags.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-peercaching-and-setconfigurationflags.md
---

# bitsadmin peercaching and setconfigurationflags

Sets the configuration flags that determine if the computer can serve content to peers and if it can download content from peers.

## Syntax

```
bitsadmin /peercaching /setconfigurationflags <job> <value>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| value | An unsigned integer with the following interpretation for the bits in the binary representation:<br>- To allow the job's data to be downloaded from a peer, set the least significant bit.<br>- To allow the job's data to be served to peers, set the second bit from the right. |

## Examples

To specify the job's data to be downloaded from peers for the job named *myDownloadJob*:

```
bitsadmin /peercaching /setconfigurationflags myDownloadJob 1
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)
- [bitsadmin peercaching command](bitsadmin-peercaching)