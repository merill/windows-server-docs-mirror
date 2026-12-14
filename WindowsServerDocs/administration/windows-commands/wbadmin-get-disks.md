---
title: wbadmin get disks | Microsoft Learn
description: Reference article for the wbadmin get disks command, which lists the internal and external disks that are currently online for the local computer.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wbadmin-get-disks
platformId: a0112f92-79a1-9ff8-8e1c-9b0bef0be8e7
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
document_id: d254078a-99ab-ece9-e493-d97e1bda45a9
document_version_independent_id: 18e9aed5-1fde-9b8a-f3b8-faaac9073b68
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/wbadmin-get-disks.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/wbadmin-get-disks
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/wbadmin-get-disks.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/wbadmin-get-disks.md
---

# wbadmin get disks

Lists the internal and external disks that are currently online for the local computer.

To list the online disks using this command, you must be a member of the **Backup Operators** group or the **Administrators** group, or you must have been delegated the appropriate permissions. In addition, you must run **wbadmin** from an elevated command prompt, by right-clicking **Command Prompt**, and then selecting **Run as administrator**.

## Syntax

```
wbadmin get disks
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [wbadmin command](wbadmin)
- [Get-WBDisk](/en-us/powershell/module/windowsserverbackup/get-wbdisk)