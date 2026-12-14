---
title: retain | Microsoft Learn
description: Reference article for the retain command, which prepares an existing dynamic volume for use as a boot or system volume.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/retain
platformId: 0bd6b358-ee43-be08-4624-4430968d4d9d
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
document_id: 1b988039-d156-8304-e07e-7ea527fcda21
document_version_independent_id: 86ebce41-ec58-97f0-df13-4346dcb69872
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/retain.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/retain
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/retain.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/retain.md
---

# retain

Prepares an existing simple dynamic volume for use as a boot or system volume. If you use a master boot record (MBR) dynamic disk, this command creates a partition entry in the master boot record. If you use a GUID partition table (GPT) dynamic disk, this command creates a partition entry in the GUID partition table.

## Syntax

```
retain
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)