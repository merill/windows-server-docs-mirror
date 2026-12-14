---
title: freedisk | Microsoft Learn
description: Reference article for the freedisk command, which checks to see if the specified amount of disk space is available before continuing with an installation process.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/freedisk
platformId: b5c5d622-b036-de2a-f728-2e0538672c44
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
document_id: 792e81a9-2f64-37b0-b0ed-e03b6b508e45
document_version_independent_id: ce82042b-0663-da95-214d-28ab726afb68
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/freedisk.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/freedisk
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/freedisk.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/freedisk.md
---

# freedisk

Checks to see if the specified amount of disk space is available before continuing with an installation process.

## Syntax

```
freedisk [/s <computer> [/u [<domain>\]<user> [/p [<password>]]]] [/d <drive>] [<value>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /s `<computer>` | Specifies the name or IP address of a remote computer (do not use backslashes). The default is the local computer. This parameter applies to all files and folders specified in the command. |
| /u [`<domain>`\]`<user>` | Runs the script with the permissions of the specified user account. The default is system permissions. |
| /p [`<password>`] | Specifies the password of the user account that is specified in **/u**. |
| /d `<drive>` | Specifies the drive for which you want to find out the availability of free space. You must specify `<drive>` for a remote computer. |
| `<value>` | Checks for a specific amount of free disk space. You can specify `<value>` in bytes, KB, MB, GB, TB, PB, EB, ZB, or YB. |

#### Remarks

- Using the **/s**, **/u**, and **/p** command-line options are available only when you use **/s**. You must use **/p** with **/u**to provide the user's password.
- For unattended installations, you can use **freedisk** in installation batch files to check for the prerequisite amount free space before continuing with the installation.
- When you use **freedisk** in a batch file, it returns a **0** if there's enough space and a **1** if there's not enough space.

### Examples

To determine whether there are at least 50 MB of free space available on drive C, type:

```
freedisk 50mb
```

Output similar to the following example appears on the screen:

```
INFO: The specified 52,428,800 byte(s) of free space is available on current drive.
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)