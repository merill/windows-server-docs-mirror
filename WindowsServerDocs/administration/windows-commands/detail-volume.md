---
title: detail volume | Microsoft Learn
description: Reference article for detail volume, which displays the disks on which the current volume resides.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/detail-volume
platformId: 548e37e0-e3c1-cb55-b422-3a0a55d528d1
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
document_id: 3530ca03-20db-9276-8bb4-7db0ed29df49
document_version_independent_id: 3d0c14b2-ed39-371b-a77c-ded982b121de
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/detail-volume.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/detail-volume
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/detail-volume.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/detail-volume.md
---

# detail volume

Displays the disks on which the current volume resides. Before you begin, you must select a volume for this operation to succeed. Use the [select volume](select-volume) command to select a volume and shift the focus to it. The volume details aren't applicable to read-only volumes, such as a DVD-ROM or CD-ROM drive.

## Syntax

```
detail volume
```

## Examples

To see all the disks in which the current volume resides, type:

```
detail volume
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [select volume](select-volume)
- [detail command](detail)