---
title: title | Microsoft Learn
description: Reference article for the title command, which creates a title for the Command Prompt window.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/title
platformId: 7edce41f-9d20-1f40-84ae-8ba9e490284b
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
document_id: f05b63c9-f06b-4b8c-5348-3b0117ac0035
document_version_independent_id: 7c99c37f-2a03-0051-4c54-7bdafacb714b
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/title.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/title
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/title.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/title.md
---

# title

Creates a title for the Command Prompt window.

## Syntax

```
title [<string>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<string>` | Specifies the text to appear as the title of the Command Prompt window. |
| /? | Displays help at the command prompt. |

#### Remarks

- To create window title for batch programs, include the **title** command at the beginning of a batch program.
- After a window title is set, you can reset it only by using the **title** command.

## Examples

To change the Command Prompt window title to *Updating Files* while the batch file executes the **copy** command, and then to return the title back to *Command Prompt*, type the following script:

```
@echo off
title Updating Files
copy \\server\share\*.xls c:\users\common\*.xls
echo Files Updated.
title Command Prompt
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)