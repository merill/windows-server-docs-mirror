---
title: nslookup set root | Microsoft Learn
description: Reference article for the nslookup set root command, which changes the name of the root server that's used for queries.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup-set-root
platformId: 67434680-11b4-c860-d12e-e5f6beec9aa0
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
document_id: 629cc99a-4529-8fff-9c21-b3e26b31027c
document_version_independent_id: a76ec88d-be84-f0e9-21bf-c8d7e2d0b9de
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/nslookup-set-root.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/nslookup-set-root
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/nslookup-set-root.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/nslookup-set-root.md
---

# nslookup set root

Changes the name of the root server used for queries.

Note

This command supports the [nslookup root](nslookup-root) command.

## Syntax

```
set root=<rootserver>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<rootserver>` | Specifies the new name for the root server. The default value is **ns.nic.ddn.mil**. |
| /? | Displays help at the command prompt. |
| /help | Displays help at the command prompt. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [nslookup root](nslookup-root)