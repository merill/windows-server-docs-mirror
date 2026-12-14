---
title: ren | Microsoft Learn
description: Reference article for the ren command, which renames a file or directory.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ren
platformId: 9f73e2ed-dd21-54eb-cb0f-833d5d82b572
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
ms.date: 2018-07-11T00:00:00Z
document_id: 54d66847-a721-6cca-98c5-8e52499686af
document_version_independent_id: 87f1e6a4-dafa-11a8-ea95-806a33f65e4b
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ren.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ren
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ren.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ren.md
---

# ren

Renames files or directories.

Note

This command is the same as the [rename command](rename).

## Syntax

```
ren [<drive>:][<path>]<filename1> <filename2>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `[<drive>:][<path>]<filename1>` | Specifies the location and name of the file or set of files you want to rename. *Filename1* can include wildcard characters (**\*** and **?**). |
| `<filename2>` | Specifies the new name for the file. You can use wildcard characters to specify new names for multiple files. |
| /? | Displays help at the command prompt. |

#### Remarks

- You can't specify a new drive or path when renaming files. You also can't use this command to rename files across drives or to move files to a different directory.
- Characters represented by wildcard characters in *filename2* will be identical to the corresponding characters in *filename1*.
- *Filename2* must be a unique file name. If *filename2* matches an existing file name, the following message appears: `Duplicate file name or file not found`.

### Examples

To change all the .txt file name extensions in the current directory to .doc extensions, type:

```
ren *.txt *.doc
```

To change the name of a directory from *Chap10* to *Part10*, type:

```
ren chap10 part10
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [rename command](rename)