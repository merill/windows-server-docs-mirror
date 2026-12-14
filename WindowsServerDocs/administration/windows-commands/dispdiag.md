---
title: dispdiag | Microsoft Learn
description: Reference article for the dispdiag command, which logs display information to a file.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dispdiag
platformId: 5cf3bd5f-2775-fc3b-345b-5fa2f522b127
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
document_id: 80267890-4c1a-cefe-c635-b7e15d75448e
document_version_independent_id: c1898e1d-35c6-7ef6-9d34-e91179543fc8
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/dispdiag.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/dispdiag
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/dispdiag.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/dispdiag.md
---

# dispdiag

Logs display information to a file.

## Syntax

```
dispdiag [-testacpi] [-d] [-delay <seconds>] [-out <filepath>]
```

#### Parameters

| Parameter | Description |
| --- | --- |
| - testacpi | Runs hotkey diagnostics test. Displays the key name, code and scan code for any key pressed during the test. |
| -d | Generates a dump file with test results. |
| -delay `<seconds>` | Delays the collection of data by specified time in *seconds*. |
| -out `<filepath>` | Specifies path and filename to save collected data. This must be the last parameter. |
| -? | Displays available command parameters and provides help for using them. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)