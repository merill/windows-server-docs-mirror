---
title: vssadmin list shadows | Microsoft Learn
description: A description of the vssadmin list shadows command, which lists all existing shadow copies of a specified volume.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/vssadmin-list-shadows
platformId: a6e13029-337a-7608-64de-91852f8022c4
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
ms.date: 2018-05-18T00:00:00Z
document_id: 2d740706-3408-a5f3-4bcf-c18eebce8ec3
document_version_independent_id: 5059601f-750a-0226-5ce0-6182f278c37d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/vssadmin-list-shadows.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/vssadmin-list-shadows
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/vssadmin-list-shadows.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/vssadmin-list-shadows.md
---

# vssadmin list shadows

Lists all existing shadow copies of a specified volume. If you use this command without parameters, it displays all volume shadow copies on the computer in the order dictated by **Shadow Copy Set**.

## Syntax

```
vssadmin list shadows [/for=<ForVolumeSpec>] [/shadow=<ShadowID>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /for=`<ForVolumeSpec>` | Specifies which volume the shadow copies will be listed for. |
| /shadow=`<ShadowID>` | Lists the shadow copy specified by ShadowID. To get the shadow copy ID, use the [vssadmin list shadows command](vssadmin-list-shadows). When you type a shadow copy ID, use the following format, where each *X* represents a hexadecimal character:<br>`{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}` |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [vssadmin command](vssadmin)
- [vssadmin list shadows command](vssadmin-list-shadows)