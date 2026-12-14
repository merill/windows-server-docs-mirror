---
title: regsvr32 | Microsoft Learn
description: Reference article for the regsvr32 command, which registers .dll files as command components in the registry.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/regsvr32
platformId: 33f88f78-1632-b74f-1727-22694d4908e9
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
document_id: 9ba03ce5-dfcb-8492-9938-3eef9a744c3a
document_version_independent_id: b3b1fe77-7cb2-cb83-c986-cbfb9a569d1a
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/regsvr32.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/regsvr32
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/regsvr32.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/regsvr32.md
---

# regsvr32

Registers .dll files as command components in the registry.

## Syntax

```
regsvr32 [/u] [/s] [/n] [/i[:cmdline]] <Dllname>
```

### Parameters

| Parameter | Description |
| --- | --- |
| /u | Unregisters server. |
| /s | Prevents displaying messages. |
| /n | Prevents calling **DllRegisterServer**. This parameter requires you to also use the **/i** parameter. |
| /i:`<cmdline>` | Passes an optional command-line string (*cmdline*) to **DllInstall**. If you use this parameter with the **/u** parameter, it calls **DllUninstall**. |
| `<Dllname>` | The name of the .dll file that will be registered. |
| /? | Displays help at the command prompt. |

### Examples

To register the .dll for the Active Directory Schema, type:

```
regsvr32 schmmgmt.dll
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)