---
title: expand vdisk | Microsoft Learn
description: Reference article for the expand vdisk command, which expands a virtual hard disk (VHD) to a specified size.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/expand-vdisk
platformId: 25da9d7c-d324-647c-db5a-8b1b41602117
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
document_id: d4bf76f3-73e6-1d63-641f-847ca717bf18
document_version_independent_id: dbfd6085-572c-e6d7-1b67-d993beea1927
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/expand-vdisk.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/expand-vdisk
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/expand-vdisk.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/expand-vdisk.md
---

# expand vdisk

Expands a virtual hard disk (VHD) to a specified size.

A VHD must be selected and detached for this operation to succeed. Use the [select vdisk command](select-vdisk) to select a volume and shift the focus to it.

## Syntax

```
expand vdisk maximum=<n>
```

### Parameters

| Parameter | Description |
| --- | --- |
| maximum=`<n>` | Specifies the new size for the VHD in megabytes (MB). |

### Examples

To expand the selected VHD to 20 GB, type:

```
expand vdisk maximum=20000
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [select vdisk command](select-vdisk)
- [attach vdisk command](attach-vdisk)
- [compact vdisk command](compact-vdisk)
- [detach vdisk command](detach-vdisk)
- [detail vdisk command](detail-vdisk)
- [merge vdisk command](merge-vdisk)
- [list command](list)