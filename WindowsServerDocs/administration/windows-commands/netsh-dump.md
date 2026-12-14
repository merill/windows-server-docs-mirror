---
title: netsh dump | Microsoft Learn
description: Reference article for the netsh dump command that allows exporting network configuration settings to a text file.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-dump
platformId: 5cbb4867-1e1f-d821-b0ad-ab9d8fc32fc6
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
ms.date: 2025-07-25T00:00:00Z
document_id: a9ab7550-ce42-169c-98a9-813530b483d7
document_version_independent_id: a9ab7550-ce42-169c-98a9-813530b483d7
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/netsh-dump.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/netsh-dump
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/netsh-dump.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/netsh-dump.md
---

# netsh dump

The `netsh dump` command generates a script that saves the system's current network settings. By running this command, you produce a script that can be used to recreate the same settings later or on a different device.

## Syntax

```
netsh dump
```

## Parameters

| Command | Description |
| --- | --- |
| dump | Exports the network configuration details and settings to your device. |

## Example

To export your network configuration settings to a file named "netsh\_config.txt" and save it in **C:\NetConfig**, run the following command:

```cmd
netsh dump > "C:\NetConfig\netsh_config.txt"
```