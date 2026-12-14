---
title: set commands | Microsoft Learn
description: Reference article for the set commands, which sets the context, options, verbose mode, and metadata file for shadow copy creation.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/set
platformId: 77448888-3fb1-3580-8692-6388c3cd4360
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
document_id: 4b224e61-7f5c-751a-3c21-3af5418083f0
document_version_independent_id: b0b8cf60-c1de-2ce6-5bdb-dd1eeb009101
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/set.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/set
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/set.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/set.md
---

# set commands

Sets the context, options, verbose mode, and metadata file for shadow copy creation. If used without parameters, **set** lists all current settings.

## Syntax

```
set
set context
set option
set verbose
set metadata
```

### Parameters

| Parameters | Description |
| --- | --- |
| [set context](set-context) | Sets the context for shadow copy creation. |
| [set metadata](set-metadata) | Sets the name and location of the shadow creation metadata file. |
| [set option](set-option) | Sets options for shadow copy creation. |
| [set verbose](set-verbose) | Turns the verbose output mode on or off. |
| /? | Displays help at the command prompt. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)