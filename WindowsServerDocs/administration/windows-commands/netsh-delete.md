---
title: netsh delete | Microsoft Learn
description: Reference article for the netsh delete command that removes a helper dll.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-delete
platformId: fecdb00e-fedf-5765-533f-eb75e975f60a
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
document_id: d2ff59df-a9b4-3a67-e710-d2ad772ad671
document_version_independent_id: d2ff59df-a9b4-3a67-e710-d2ad772ad671
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/netsh-delete.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/netsh-delete
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/netsh-delete.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/netsh-delete.md
---

# netsh delete

The `netsh delete` command is used to remove helper Dynamic Link Libraries (DLL) allowing for more specialized network configurations.

## Syntax

```
netsh delete helper [file]
```

## Parameters

| Command | Description |
| --- | --- |
| helper | Calls the helper DLL file. |

## Example

To remove a helper DLL located at **C:\dlls\HelperDLL.dll**, run the following command:

```cmd
netsh delete helper C:\dlls\HelperDLL.dll
```