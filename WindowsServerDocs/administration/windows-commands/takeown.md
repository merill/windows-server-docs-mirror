---
title: takeown | Microsoft Learn
description: Reference article for the takeown command, which enables an administrator to recover access to a file that was previously denied.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/takeown
platformId: 5af29ab2-adfe-7ff1-4206-1ebc37979bc8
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
ms.date: 2025-11-04T00:00:00Z
document_id: dc00bc99-0b73-9ffd-f3bb-64569079dbcb
document_version_independent_id: a8aadbc5-1ea3-71e6-7989-25daf422636d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/takeown.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/takeown
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/takeown.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/takeown.md
---

# takeown

Enables an administrator to recover access to a file that previously was denied, by making the administrator the owner of the file. This command is typically used on batch files.

## Syntax

```
takeown [/s <computer> [/u [<domain>\]<username> [/p [<password>]]]] /f <filename> [/a] [/r [/d {Y|N}]]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /s `<computer>` | Specifies the name or IP address of a remote computer (do not use backslashes). The default value is the local computer. This parameter applies to all of the files and folders specified in the command. |
| /u `[<domain>\]<username>` | Runs the script with the permissions of the specified user account. The default value is system permissions. |
| /p `[<[password>]` | Specifies the password of the user account that is specified in the **/u** parameter. |
| /f `<filename>` | Specifies the file name or directory name pattern. You can use the wildcard character `*` when specifying the pattern. You can also use the syntax `<sharename>\<filename>`. |
| /a | Gives ownership to the Administrators group instead of the current user. If you don't specify this option, file ownership is given to the user who is currently logged on to the computer. |
| /r | Performs a recursive operation on all files in the specified directory and subdirectories. |
| /d `{Y | N}` | Suppresses the confirmation prompt that is displayed when the current user does not have the **List Folder** and **Read** permissions on a specified directory, and instead uses the specified default value. Valid values for the **/d** option are:<br>- **Y** - Take ownership of the directory. The directory permissions are replaced with permission granting the user full control only.<br>- **N** - Skip the directory.<br>    **NOTE**You must use this option in conjunction with the **/r** option. |
| /? | Displays help at the command prompt. |

## Remarks

- Mixed patterns using (**?** and **\***) aren't supported by **takeown** command.
- After deleting the lock with **takeown**, you might have to use Windows Explorer to give yourself full permissions to the files and directories before you can delete them.

## Examples

To take ownership of a file named *Lostfile*, type:

```
takeown /f lostfile
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)