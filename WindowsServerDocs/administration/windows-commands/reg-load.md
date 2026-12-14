---
title: reg load | Microsoft Learn
description: Reference article for the reg load command, which writes saved subkeys and entries into a different subkey in the registry.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-load
platformId: 2c0fcfa1-f84c-a542-6279-a3cc93bcd803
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
document_id: 9681e72f-125f-e08d-26ba-5136eb302164
document_version_independent_id: 7463fb20-7e07-8123-fd22-6a87a69d3acc
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/reg-load.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/reg-load
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/reg-load.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/reg-load.md
---

# reg load

Writes saved subkeys and entries into a different subkey in the registry. This command is intended for use with temporary files that are used for troubleshooting or editing registry entries.

## Syntax

```
reg load <keyname> <filename>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<keyname>` | Specifies the full path of the subkey to be loaded. To specify a remote computer, include the computer name (in the format `\\<computername>\`) as part of the *keyname*. Omitting `\\<computername>\` causes the operation to default to the local computer. The *keyname* must include a valid root key. Valid root keys for the local computer are: **HKLM**, **HKCU**, **HKCR**, **HKU**, and **HKCC**. If a remote computer is specified, valid root keys are: **HKLM** and **HKU**. If the registry key name contains a space, enclose the key name in quotes. |
| `<filename>` | Specifies the name and path of the file to be loaded. This file must be created in advance by using the **reg save** command, and must have a .hiv extension. |
| /? | Displays help at the command prompt. |

#### Remarks

- The return values for the **reg load** operation are:

    | Value | Description |
    | --- | --- |
    | 0 | Success |
    | 1 | Failure |

### Examples

To load the file named TempHive.hiv to the key HKLM\TempHive, type:

```
reg load HKLM\TempHive TempHive.hiv
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [reg save command](reg-save)