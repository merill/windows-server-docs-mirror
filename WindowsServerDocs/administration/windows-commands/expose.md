---
title: expose | Microsoft Learn
description: Reference article for the expose command, which exposes a persistent shadow copy as a drive letter, share, or mount point.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/expose
platformId: 6c6d6b3c-c836-5847-5b57-e268d4a076da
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
document_id: ecd1b0cb-78b7-5316-6f3b-cd9af153ccc5
document_version_independent_id: 8c88969a-f45b-e31d-bfc8-9f635c89d4e8
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/expose.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/expose
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/expose.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/expose.md
---

# expose

Exposes a persistent shadow copy as a drive letter, share, or mount point.

## Syntax

```
expose <shadowID> {<drive:> | <share> | <mountpoint>}
```

### Parameters

| Parameter | Description |
| --- | --- |
| shadowID | Specifies the shadow ID of the shadow copy you want to expose. You can also use an existing alias or an environment variable in place of *shadowID*. Use **add** without parameters to see existing aliases. |
| `<drive:>` | Exposes the specified shadow copy as a drive letter (for example, `p:`). |
| `<share>` | Exposes the specified shadow copy at a share (for example, `\\machinename`). |
| `<mountpoint>` | Exposes the specified shadow copy to a mount point (for example, `C:\shadowcopy`). |

### Examples

To expose the persistent shadow copy associated with the VSS\_SHADOW\_1 environment variable as drive X, type:

```
expose %vss_shadow_1% x:
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [diskshadow command](diskshadow)