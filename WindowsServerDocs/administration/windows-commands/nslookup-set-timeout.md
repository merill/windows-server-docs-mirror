---
title: nslookup set timeout | Microsoft Learn
description: Reference article for the nslookup set timeout command, which changes the initial number of seconds to wait for a reply to a lookup request.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup-set-timeout
platformId: 6e5339f7-8ff0-0439-2f0c-e6769e68f1ad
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
document_id: c16b7395-b08e-1cdd-1c17-c502e96bc0f5
document_version_independent_id: b1f4227c-b27e-27c7-35f2-774d0b387ed2
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/nslookup-set-timeout.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/nslookup-set-timeout
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/nslookup-set-timeout.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/nslookup-set-timeout.md
---

# nslookup set timeout

Changes the number of seconds to wait for a reply to a lookup request. Use the [nslookup set retry](nslookup-set-retry) command to determine the number of times to try to send the request.

## Syntax

```
set timeout=<number>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<number>` | Specifies the number of seconds to wait for a reply. The default number of seconds to wait is **2**. |
| /? | Displays help at the command prompt. |
| /help | Displays help at the command prompt. |

### Examples

To set the timeout for getting a response to 5 seconds:

```
set timeout=5
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [nslookup set retry](nslookup-set-retry)