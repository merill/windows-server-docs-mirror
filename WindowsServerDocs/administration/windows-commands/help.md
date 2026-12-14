---
title: help | Microsoft Learn
description: Reference article for the help command, which displays a list of the available commands or detailed help information on a specified command.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/help
platformId: 1e65a812-aef0-7c7a-d394-39513d2705f3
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
author: robinharwood
ms.author: roharwoo
ms.date: 2017-10-16T00:00:00Z
document_id: a27ed85d-a706-eb57-6146-2bb35cac7139
document_version_independent_id: d8dc34d3-2992-4816-ed55-34ff73d559f3
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/help.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/help
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/help.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/help.md
---

# help

Displays a list of the available commands or detailed help information on a specified command. If used without parameters, **help** lists and briefly describes every system command.

## Syntax

```
help [<command>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<command>` | Specifies the command for which to display detailed help information. |

### Examples

To view information about the **robocopy** command, type:

```
help robocopy
```

To display a list of all commands available in DiskPart, type:

```
help
```

To display detailed help information about how to use the **create partition primary** command in DiskPart, type:

```
help create partition primary
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)