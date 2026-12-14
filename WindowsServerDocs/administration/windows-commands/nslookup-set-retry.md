---
title: nslookup set retry | Microsoft Learn
description: Reference article for the nslookup set retry command, which sets the number of tries to get information from a specified server.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup-set-retry
platformId: 217947f5-9493-494c-6264-de797e71c4e6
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
document_id: baa693b9-b517-7041-ff8b-cd4bcc269425
document_version_independent_id: 95f41462-7284-1752-af6a-b31d5b072e3c
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/nslookup-set-retry.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/nslookup-set-retry
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/nslookup-set-retry.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/nslookup-set-retry.md
---

# nslookup set retry

This command sets the number of times a request is resent to a server for information, before giving up.

Note

To change the length of time before the request times out, use the [nslookup set timeout](nslookup-set-timeout) command.

## Syntax

```
set retry=<number>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<number>` | Specifies the new value for the number of retries. The default number of retries is **1**. |
| /? | Displays help at the command prompt. |
| /help | Displays help at the command prompt. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [nslookup set timeout](nslookup-set-timeout)