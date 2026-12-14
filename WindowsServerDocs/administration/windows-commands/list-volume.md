---
title: list volume | Microsoft Learn
description: Reference article for the list volume command, which displays a list of basic and dynamic volumes on all disks.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/list-volume
platformId: f33fa80f-f453-44e5-4a86-0b17ce11c5b0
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
document_id: 2a97a7aa-3ae5-ddc6-d85d-4f34969621d9
document_version_independent_id: 778c1b56-2c6a-ba66-fd63-5202be460ae9
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/list-volume.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/list-volume
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/list-volume.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/list-volume.md
---

# list volume

Displays a list of basic and dynamic volumes on all disks.

## Syntax

```
list volume
```

### Examples

To list the detected volumes, type:

```
list volume
```

To delete *volume 2*, type:

```
delete volume=2
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)