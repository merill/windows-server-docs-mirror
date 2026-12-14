---
title: netsh add | Microsoft Learn
description: Reference article for the netsh add command that adds a helper dll.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-add
platformId: 580dbfaf-e048-861d-48b9-9ce01ecf1e7e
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
ms.date: 2025-07-24T00:00:00Z
document_id: 2a8c436b-2414-309f-9025-461d33bcf374
document_version_independent_id: 2a8c436b-2414-309f-9025-461d33bcf374
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/netsh-add.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/netsh-add
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/netsh-add.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/netsh-add.md
---

# netsh add

The `netsh add` command is used to install helper Dynamic Link Libraries (DLL) allowing for more specialized network configurations.

## Syntax

```
netsh add helper [file]
```

## Parameters

| Command | Description |
| --- | --- |
| helper | Adds a helper DLL file. |

## Example

To add a helper DLL located at **C:\dlls\HelperDLL.dll**, run the following command:

```cmd
netsh add helper C:\dlls\HelperDLL.dll
```