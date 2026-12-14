---
title: edit | Microsoft Learn
description: Reference article for the edit command, which starts the MS-DOS Editor, so you can create and change ASCII text files.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/edit
platformId: d47cdc65-c993-914d-5f38-605ebfa9dbb5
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
document_id: 0a33810a-1372-cc85-10df-3f2aad2ae812
document_version_independent_id: 3440fe6d-61d8-3b9a-8316-4db564a2b3da
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/edit.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/edit
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/edit.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/edit.md
---

# edit

Starts the MS-DOS Editor, which creates and changes ASCII text files.

## Syntax

```
edit [/b] [/h] [/r] [/s] [/<nnn>] [[<drive>:][<path>]<filename> [<filename2> [...]]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `[<drive>:][<path>]<filename> [<filename2> [...]]` | Specifies the location and name of one or more ASCII text files. If the file doens't exist, MS-DOS Editor creates it. If the file exists, MS-DOS Editor opens it and displays its contents on the screen. The *filename* option can contain wildcard characters (**\*** and **?**). Separate multiple file names with spaces. |
| /b | Forces monochrome mode, so that MS-DOS Editor displays in black and white. |
| /h | Displays the maximum number of lines possible for the current monitor. |
| /r | Loads file(s) in read-only mode. |
| /s | Forces the use of short filenames. |
| `<nnn>` | Loads binary file(s), wrapping lines to *nnn* characters wide. |
| /? | Displays help at the command prompt. |

#### Remarks

- For additional help, open MS-DOS Editor, and then press the F1 key.
- Some monitors don't support the display of shortcut keys by default. If your monitor doesn't display shortcut keys, use **/b**.

### Examples

To open MS-DOS Editor, type:

```
edit
```

To create and modify a file named *newtextfile.txt* in the current directory, type:

```
edit newtextfile.txt
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)