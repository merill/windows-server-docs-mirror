---
title: ksetup setcomputerpassword | Microsoft Learn
description: Reference article for the ksetup setcomputerpassword command, which sets the password for the local computer.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ksetup-setcomputerpassword
platformId: 12564289-9a9e-8ac8-ba8a-090a28ed07ab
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
document_id: 7d3c919f-16fd-b795-b6c6-0de417af301f
document_version_independent_id: 146838ad-a1a8-0d6b-765e-03caeff56ded
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ksetup-setcomputerpassword.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ksetup-setcomputerpassword
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ksetup-setcomputerpassword.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ksetup-setcomputerpassword.md
---

# ksetup setcomputerpassword

Sets the password for the local computer. This command affects the computer account only and requires a restart for the password change to take effect.

Important

The computer account password isn't displayed in the registry or as output from the **ksetup** command.

## Syntax

```
ksetup /setcomputerpassword <password>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<password>` | Specifies the supplied password to set the computer account on the local computer. The password can only be set by using an account with administrative privileges, and the password must be from 1 to 156 alphanumeric or special characters. |

### Examples

To change the computer account password on the local computer from *IPops897* to *IPop$897!*, type:

```
ksetup /setcomputerpassword IPop$897!
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [ksetup command](ksetup)