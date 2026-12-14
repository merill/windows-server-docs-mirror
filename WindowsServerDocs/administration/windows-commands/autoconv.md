---
title: autoconv | Microsoft Learn
description: Reference article for the autoconv command, which converts file allocation table (Fat) and Fat32 volumes to the NTFS file system.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/autoconv
platformId: 96cb9673-6369-f6f3-4897-79b62cf53626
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
document_id: 3749b2f8-609d-733b-0dc8-7260bba6679b
document_version_independent_id: 5600c4fd-c73d-d608-1984-d7cdb263949f
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/autoconv.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/autoconv
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/autoconv.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/autoconv.md
---

# autoconv

Converts file allocation table (Fat) and Fat32 volumes to the NTFS file system, leaving existing files and directories intact at startup after **autochk** runs. volumes converted to the NTFS file system cannot be converted back to Fat or Fat32.

Important

You can't run **autoconv** from the command-line. This can only run at startup, if set through **convert.exe**.

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [autochk command](autochk)
- [convert command](convert)