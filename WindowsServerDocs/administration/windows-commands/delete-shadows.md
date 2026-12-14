---
title: delete shadows | Microsoft Learn
description: Reference article for the delete shadows command, which deletes shadow copies.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/delete-shadows
platformId: ecd215ff-e719-efee-0928-79bad214d227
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
document_id: 41a5809a-03fd-c7d3-dca6-fe399e49f3e0
document_version_independent_id: 3898abf3-9428-1f2e-a59d-5c91d837a582
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/delete-shadows.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/delete-shadows
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/delete-shadows.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/delete-shadows.md
---

# delete shadows

Deletes shadow copies.

## Syntax

```
delete shadows [all | volume <volume> | oldest <volume> | set <setID> | id <shadowID> | exposed {<drive> | <mountpoint>}]
```

### Parameters

| Parameter | Description |
| --- | --- |
| all | Deletes all shadow copies. |
| volume `<volume>` | Deletes all shadow copies of the given volume. |
| oldest `<volume>` | Deletes the oldest shadow copy of the given volume. |
| set `<setID>` | Deletes the shadow copies in the Shadow Copy Set of the given ID. You can specify an alias by using the **%** symbol if the alias exists in the current environment. |
| id `<shadowID>` | Deletes a shadow copy of the given ID. You can specify an alias by using the **%** symbol if the alias exists in the current environment. |
| exposed {`<drive>` | `<mountpoint>`} | Deletes shadow copies exposed at the specified drive or mount point. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [delete command](delete)