---
title: rundll32 | Microsoft Learn
description: Reference article for the rundll32 command, which loads and runs 32-bit dynamic-link libraries (DLLs).
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/rundll32
platformId: b68bc7c7-d661-7df4-efb9-3762ec547d8d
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
document_id: 09a448aa-499f-1489-5cd5-b519cb4be8d2
document_version_independent_id: f8c0c0a4-2ca0-a7a4-d56a-3457ea6eec46
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/rundll32.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/rundll32
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/rundll32.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/rundll32.md
---

# rundll32

Loads and runs 32-bit dynamic-link libraries (DLLs). There are no configurable settings for Rundll32. Help information is provided for a specific DLL you run with the **rundll32** command.

You must run the **rundll32** command from an elevated command prompt. To open an elevated command prompt, click **Start**, right-click **Command Prompt**, and then click **Run as administrator**.

## Syntax

```
rundll32 <DLLname>
```

### Parameters

| Parameter | Description |
| --- | --- |
| [Rundll32 printui.dll,PrintUIEntry](rundll32-printui) | Displays the printer user interface. |

## Remarks

Rundll32 can only call functions from a DLL explicitly written to be called by Rundll32.

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)