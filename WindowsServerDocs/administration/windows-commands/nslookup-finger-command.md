---
title: nslookup finger | Microsoft Learn
description: Reference article for the nslookup finger command, which connects with the finger server on the current device.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup-finger-command
platformId: f13541f4-e2a1-882c-95c0-451a183f831c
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
document_id: e9b48015-395e-fab1-908f-5be239c80ef0
document_version_independent_id: 681dd8ee-8961-a065-ef1e-b8c0e75335dd
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/nslookup-finger-command.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/nslookup-finger-command
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/nslookup-finger-command.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/nslookup-finger-command.md
---

# nslookup finger

Connects with the finger server on the current device.

## Syntax

```
finger [<username>] [{[>] <filename> | [>>] <filename>}]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<username>` | Specifies the name of the user to look up. |
| `<filename>` | Specifies a file name in which to save the output. You can use the greater than (`>`) and double greater than (`>>`) characters to redirect the output in the usual manner. |
| /? | Displays help at the command prompt. |
| /help | Displays help at the command prompt. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)