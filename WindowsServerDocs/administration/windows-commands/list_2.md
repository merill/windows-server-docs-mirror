---
title: list (diskshadow) | Microsoft Learn
description: Reference article for the list command, which displays information about the shadow copy (snapshot) set of an existing drive or volume.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/list_2
platformId: 1bfd4266-99f6-df11-a904-674525b83428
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
ms.date: 2023-10-12T00:00:00Z
document_id: f686135a-9689-757e-5bfa-40c946aba199
document_version_independent_id: f686135a-9689-757e-5bfa-40c946aba199
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/list_2.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/list_2
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/list_2.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/list_2.md
---

# list (diskshadow)

Lists writers, shadow copies, or currently registered shadow copy providers that are on the system. If used without parameters, list displays help at the command prompt.

For examples of how to use this command, see Examples.

## Syntax

```
list writers [metadata | detailed | status]
list shadows {all | set <SetID> | id <ShadowID>}
list providers
```

### Parameters

| Parameter | Description |
| --- | --- |
| writers | Lists writers. See [List writers](list-writers) for syntax and parameters. |
| shadows | Lists persistent and existing non-persistent shadow copies. See [List shadows](list-shadows) for syntax and parameters. |
| providers | Lists currently registered shadow copy providers. See [List providers](list-providers) for syntax and parameters. |

### Examples

To list all shadow copies, type:

```
list shadows all
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)