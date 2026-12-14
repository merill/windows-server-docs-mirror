---
title: move | Microsoft Learn
description: Reference article for the move command, which moves one or more files from one directory to another directory.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/move
platformId: 42e2d241-ebb1-01ce-3b3d-92e737b5e2fa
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
ms.date: 2025-08-15T00:00:00Z
document_id: 8ed20aad-3112-c2cc-466f-48e09a1854f1
document_version_independent_id: 708cccea-201e-3a10-dd6b-815d7c6ec1ec
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/move.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/move
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/move.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/move.md
---

# move

Moves one or more files from one directory to another directory.

Important

Moving encrypted files to a volume that doesn't support Encrypting File System (EFS) results in an error. You must first decrypt the files or move them to a volume that supports EFS.

## Syntax

```
move [{/y|-y}] [<source>] [<target>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /y | Stops prompting for confirmation that you want to overwrite an existing destination file. This parameter might be preset in the COPYCMD environment variable. You can override this preset by using the **/-y** parameter. The default is to prompt before overwriting files, unless the command is run from within a batch script. |
| /-y | Starts prompting for confirmation that you want to overwrite an existing destination file. |
| `<source>` | Specifies the path and name of the file or files to move. To move or rename a directory, the *source* should be the current directory path and name. |
| `<target>` | Specifies the path and name to move files to. To move or rename a directory, the *target* should be the desired directory path and name. |
| /? | Displays help at the command prompt. |

### Examples

To move all files with the .xls extension from the *\Data* directory to the *\Second\_Q\Reports* directory, type:

```
move \data\*.xls \second_q\reports\
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)