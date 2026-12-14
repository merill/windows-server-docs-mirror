---
title: pushprinterconnections | Microsoft Learn
description: Reference article for the pushprinterconnections command, which reads Deployed Printer Connection settings from Group Policy and deploys/removes printer connections as needed.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pushprinterconnections
platformId: 949b3d28-bffb-4eba-f7c9-969dca2bfc19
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
document_id: 17679e17-7b25-7778-3672-b155f742a901
document_version_independent_id: d078658d-5f35-8c81-10b4-7f6919754278
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/pushprinterconnections.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/pushprinterconnections
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/pushprinterconnections.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/pushprinterconnections.md
---

# pushprinterconnections

Reads Deployed Printer Connection settings from Group Policy and deploys/removes printer connections as needed.

Important

This utility is for use in machine startup or user logon scripts, and shouldn't be run from the command line.

## Syntax

```
pushprinterconnections <-log> <-?>
```

### Parameters

| Parameter | Description |
| --- | --- |
| &lt;-log&gt; | Writes a per user debug log file to *%temp*, or writes a per machine debug log to *%windir%\temp*. |
| &lt;-?&gt; | Displays Help at the command prompt. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Print Command Reference](print-command-reference)
- [Deploy Printers by Using Group Policy](/en-us/previous-versions/windows/it-pro/windows-server-2003/cc722179%28v=ws.10%29)