---
title: netsh show | Microsoft Learn
description: The netsh show command displays the alias and DLL helper modules available within the netsh in Windows.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-show
platformId: 2409c3eb-d5dc-7d6d-f154-1c92317b2fcf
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
ms.date: 2025-07-29T00:00:00Z
document_id: c6dac73e-2c9b-5342-add5-44ccdfc4580e
document_version_independent_id: c6dac73e-2c9b-5342-add5-44ccdfc4580e
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/netsh-show.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/netsh-show
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/netsh-show.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/netsh-show.md
---

# netsh show

The `netsh show` command displays information about defined command aliases and available dynamic link library (DLL) modules.

## Syntax

```
netsh show <alias> <helper>
```

## Parameters

| Parameter | Description |
| --- | --- |
| `alias` | Lists all the defined aliases in the `netsh` context. Aliases are shortcuts that can be created for longer commands or sequences. |
| `helper` | Lists all the top-level DLL helpers available. |

## Examples

To see the aliases used within your environment, run the following command:

```cmd
netsh show alias
```

To see a list of the DLL helper files used within your environment, run the following command:

```cmd
netsh show helper
```