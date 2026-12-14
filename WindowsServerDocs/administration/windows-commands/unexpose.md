---
title: unexpose | Microsoft Learn
description: Reference article for the unexpose command, which unexposes an exposed shadow copy.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/unexpose
platformId: 020ce9cf-5328-b559-826e-8004994205da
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
document_id: 8a8bba4b-7855-fcd9-31cc-d7d250be2dab
document_version_independent_id: 5c10671d-409b-1c0c-4004-92b3bd6bb70d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/unexpose.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/unexpose
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/unexpose.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/unexpose.md
---

# unexpose

Unexposes a shadow copy that was exposed by using the [expose command](expose). The exposed shadow copy can be specified by its Shadow ID, drive letter, share, or mount point.

## Syntax

```
unexpose {<shadowID> | <drive:> | <share> | <mountpoint>}
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<shadowID>` | Displays the shadow copy specified by the given Shadow ID. You can use an existing alias or an environment variable in place of `<shadowID>`. Use the [add command](add) without parameters to see all existing aliases. |
| `<drive:>` | Displays the shadow copy associated with the specified drive letter (for example, drive P). |
| `<share>` | Displays the shadow copy associated with the specified share (for example, `\\MachineName`). |
| `<mountpoint>` | Displays the shadow copy associated with the specified mount point (for example, `C:\shadowcopy\`). |
| add | Used without parameters will show you the existing aliases. |

## Examples

To unexpose the shadow copy associated with \*drive P:\*, type:

```
unexpose P:
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [add command](add)
- [expose command](expose)