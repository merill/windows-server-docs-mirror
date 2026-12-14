---
title: exec | Microsoft Learn
description: Reference article for the exec command, which runs a script file on the local computer.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/exec
platformId: 98bf9055-7869-d33a-8e76-9472eeda35ba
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
document_id: 7ce21596-bb30-2d6f-c5c2-0c2fc8d7236f
document_version_independent_id: 2ae5111c-ab56-2379-be70-faa128545271
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/exec.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/exec
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/exec.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/exec.md
---

# exec

Runs a script file on the local computer. This command also duplicates or restores data as part of a backup or restore sequence. If the script fails, an error is returned and DiskShadow quits.

The file can be a **cmd** script.

## Syntax

```
exec <scriptfile.cmd>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<scriptfile.cmd>` | Specifies the script file to run. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [diskshadow command](diskshadow)