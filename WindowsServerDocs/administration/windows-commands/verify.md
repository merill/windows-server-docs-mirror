---
title: verify | Microsoft Learn
description: Reference article for the verify command, which tells the Command Prompt tool whether to verify your files are written correctly to a disk.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/verify
platformId: d7f93ac1-f119-9e53-7b16-8e8563429489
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
ms.date: 2022-11-01T00:00:00Z
document_id: 75156a43-c17c-fcfd-6304-488cb08dfd13
document_version_independent_id: 26bb219d-4fa7-a2e4-4b6e-220e47101b88
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/verify.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/verify
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/verify.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/verify.md
---

# verify

Tells the Command Prompt tool (cmd.exe) whether to verify your files are written correctly to a disk.

## Syntax

```
verify [on | off]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `[on \| off]` | Switches the **verify** setting on or off. |
| /? | Displays help at the command prompt. |

## Examples

To display the current **verify** setting, type:

```
verify
```

To turn the **verify** setting on, type:

```
verify on
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)