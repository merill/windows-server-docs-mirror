---
title: ftp user | Microsoft Learn
description: Reference article for the ftp user command, which specifies a user to the remote computer.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-user
platformId: c82ffb41-b2b3-2135-2198-5f2dc67c043d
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
document_id: e1559a48-782d-bae0-a1d8-0940d89e6655
document_version_independent_id: 0c93f25e-cbaa-4fcc-7e73-3850e9a82d5a
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-user.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-user
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-user.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-user.md
---

# ftp user

Specifies a user to the remote computer.

## Syntax

```
user <username> [<password>] [<account>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<username>` | Specifies a user name with which to log on to the remote computer. |
| `[<password>]` | Specifies the password for *username*. If a password is not specified but is required, the **ftp** command prompts for the password. |
| `[<account>]` | Specifies an account with which to log on to the remote computer. If an *account* isn't specified but is required, the **ftp** command prompts for the account. |

### Examples

To specify *User1* with the password *Password1*, type:

```
user User1 Password1
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)