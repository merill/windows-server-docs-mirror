---
title: compact vdisk | Microsoft Learn
description: Reference article for the compact vdisk command, which reduces the physical size of a dynamically expanding virtual hard disk (VHD) file.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/compact-vdisk
platformId: 780e53bb-307b-a50d-4896-c326637dd2da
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
document_id: fe70f545-3990-d194-ba4c-79134a972e15
document_version_independent_id: 3b452579-16c2-2935-ba45-ab7ccd719186
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/compact-vdisk.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/compact-vdisk
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/compact-vdisk.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/compact-vdisk.md
---

# compact vdisk

Reduces the physical size of a dynamically expanding virtual hard disk (VHD) file. This parameter is useful because dynamically expanding VHDs increase in size as you add files, but they do not automatically reduce in size when you delete files.

## Syntax

```
compact vdisk
```

### Remarks

- A dynamically expanding VHD must be selected for this operation to succeed. Use the [select vdisk command](select-vdisk) to select a VHD and shift the focus to it.
- You can only use compact dynamically expanding VHDs that are detached or attached as read-only.

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [attach vdisk command](attach-vdisk)
- [detail vdisk command](detail-vdisk)
- [Detach vdisk command](detach-vdisk)
- [expand vdisk command](expand-vdisk)
- [Merge vdisk command](merge-vdisk)
- [select vdisk command](select-vdisk)
- [list command](list)