---
title: nslookup set recurse | Microsoft Learn
description: Reference article for the nslookup set recurse command, which tells the Domain Name System (DNS) name server to query other servers if it can't find the information on the specified server.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup-set-recurse
platformId: f2199019-1f55-5fd2-5eeb-9be18ffa0476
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
document_id: ca35cfc7-407d-725e-3656-e64919084b17
document_version_independent_id: 3b8a3c2e-5b57-cbf3-cccb-685eca5dc55d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/nslookup-set-recurse.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/nslookup-set-recurse
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/nslookup-set-recurse.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/nslookup-set-recurse.md
---

# nslookup set recurse

Tells the Domain Name System (DNS) name server to query other servers if it can't find the information on the specified server.

## Syntax

```
set [no]recurse
```

### Parameters

| Parameter | Description |
| --- | --- |
| norecurse | Stops the Domain Name System (DNS) name server from querying other servers if it can't find the information on the specified server. |
| recurse | Tells the Domain Name System (DNS) name server to query other servers if it can't find the information on the specified server. This is the default value. |
| /? | Displays help at the command prompt. |
| /help | Displays help at the command prompt. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)