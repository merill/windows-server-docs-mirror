---
title: ftp lcd | Microsoft Learn
description: Reference article for the ftp lcd command, which changes the working directory on the local computer.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-lcd
platformId: 9cd1a566-007c-caee-de63-980a0fb9f3df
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
document_id: aa5908ab-c5c2-af5c-5e9f-efc447168186
document_version_independent_id: 8bb558bc-caf2-27c5-cce4-0f5dd2eed06c
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-lcd.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-lcd
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-lcd.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-lcd.md
---

# ftp lcd

Changes the working directory on the local computer. By default, the working directory is the directory in which the **ftp** command was started.

## Syntax

```
lcd [<directory>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `[<directory>]` | Specifies the directory on the local computer to which to change. If *directory* isn't specified, the current working directory is changed to the default directory. |

### Examples

To change the working directory on the local computer to *c:\dir1*, type:

```
lcd c:\dir1
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)