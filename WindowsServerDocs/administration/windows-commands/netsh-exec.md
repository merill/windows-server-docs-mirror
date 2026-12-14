---
title: netsh exec | Microsoft Learn
description: Reference article for the netsh exec command that runs a script file containing a series of netsh commands to automate network configuration tasks.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-exec
platformId: 2703f224-9bce-76bb-93dd-c6dac0660bdd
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
document_id: 16edafee-7a1e-5191-5267-59ce21ac7b37
document_version_independent_id: 16edafee-7a1e-5191-5267-59ce21ac7b37
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/netsh-exec.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/netsh-exec
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/netsh-exec.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/netsh-exec.md
---

# netsh exec

The `netsh exec` command executes a script file. This script file contains a series of `netsh` commands that are run sequentially when the script is executed. It automates network configuration tasks by performing complex operations without you needing to manually enter the entries.

## Syntax

```
netsh exec <ScriptFile>
```

## Parameters

| Command | Description |
| --- | --- |
| exec `<ScriptFile>` | Loads and runs the target script file. |

## Example

To load and run your script from the location **C:\NetshScripts\network\_script.txt**, run the following command:

```cmd
netsh exec "C:\NetshScripts\network_script.txt"
```