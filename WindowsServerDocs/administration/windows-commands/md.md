---
title: md | Microsoft Learn
description: Reference article for the md command, which creates a directory or subdirectory.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/md
platformId: 62391ae0-2738-17c4-7231-e79222c14b8e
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
document_id: 5923f6e9-d5d5-b824-8eed-708d0bef9627
document_version_independent_id: 649465a8-d054-a537-b869-79594e6e565d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/md.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/md
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/md.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/md.md
---

# md

Creates a directory or subdirectory. Command extensions, which are enabled by default, allow you to use a single **md** command to create intermediate directories in a specified path.

Note

This command is the same as the [mkdir command](mkdir).

## Syntax

```
md [<drive>:]<path>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<drive>`: | Specifies the drive on which you want to create the new directory. |
| `<path>` | Specifies the name and location of the new directory. The maximum length of any single path is determined by the file system. This is a required parameter. |
| /? | Displays help at the command prompt. |

### Examples

To create a directory named *Directory1* within the current directory, type:

```
md Directory1
```

To create the directory tree *Taxes\Property\Current* within the root directory, with command extensions enabled, type:

```
md \Taxes\Property\Current
```

To create the directory tree *Taxes\Property\Current* within the root directory as in the previous example, but with command extensions disabled, type the following sequence of commands:

```
md \Taxes
md \Taxes\Property
md \Taxes\Property\Current
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [mkdir command](mkdir)