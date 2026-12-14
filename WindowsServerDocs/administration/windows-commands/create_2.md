---
title: create (diskshadow) | Microsoft Learn
description: Reference article for the create command, which creates a shadow copy (snapshot) of a volume or alias.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/create_2
platformId: e31f56d3-d58d-da9b-3fa4-fc267ace15d7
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
document_id: 61265e19-b541-57ec-1ca2-8559df96e4e0
document_version_independent_id: 61265e19-b541-57ec-1ca2-8559df96e4e0
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/create_2.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/create_2
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/create_2.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/create_2.md
---

# create (diskshadow)

Starts the shadow copy creation process using the current context and option settings. Requires at least one volume in the Shadow Copy Set.

## Syntax

```
create
```

### Remarks

- You must add at least one volume with the add volume command before you can use the create command.
- You can use the begin backup command to specify a full backup rather than a copy backup.
- After you run the create command, you can use the exec command to run a duplication script for backup from the shadow copy.

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)