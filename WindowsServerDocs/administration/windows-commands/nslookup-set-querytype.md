---
title: nslookup set querytype | Microsoft Learn
description: Reference article for the nslookup set querytype command, which changes the resource record type for the query.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup-set-querytype
platformId: f2661adf-b9f2-288b-a9c9-44e07111be49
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
document_id: 66c02bef-26d7-1e6d-ed3d-2a692e1d5592
document_version_independent_id: 08ee1cc8-07c7-ea85-0062-a32e249d97ab
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/nslookup-set-querytype.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/nslookup-set-querytype
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/nslookup-set-querytype.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/nslookup-set-querytype.md
---

# nslookup set querytype

Changes the resource record type for the query. For information about resource record types, see [Request for Comment (Rfc) 1035](https://tools.ietf.org/html/rfc1035).

Note

This command is the same as the [nslookup set type](nslookup-set-type) command.

## Syntax

```
set querytype=<resourcerecordtype>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<resourcerecordtype>` | Specifies a DNS resource record type. The default resource record type is **A**, but you can use any of the following values:<br>- **A:** Specifies a computer's IP address.<br>- **ANY:** Specifies a computer's IP address.<br>- **CNAME:** Specifies a canonical name for an alias.<br>- **GID** Specifies a group identifier of a group name.<br>- **HINFO:** Specifies a computer's CPU and type of operating system.<br>- **MB:** Specifies a mailbox domain name.<br>- **MG:** Specifies a mail group member.<br>- **MINFO:** Specifies mailbox or mail list information.<br>- **MR:** Specifies the mail rename domain name.<br>- **MX:** Specifies the mail exchanger.<br>- **NS:** Specifies a DNS name server for the named zone.<br>- **PTR:** Specifies a computer name if the query is an IP address; otherwise, specifies the pointer to other information.<br>- **SOA:** Specifies the start-of-authority for a DNS zone.<br>- **TXT:** Specifies the text information.<br>- **UID:** Specifies the user identifier.<br>- **UINFO:** Specifies the user information.<br>- **WKS:** Describes a well-known service. |
| /? | Displays help at the command prompt. |
| /help | Displays help at the command prompt. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [nslookup set type](nslookup-set-type)