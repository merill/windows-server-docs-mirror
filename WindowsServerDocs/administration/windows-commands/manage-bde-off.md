---
title: manage-bde off | Microsoft Learn
description: Reference article for the manage-bde off command, which decrypts the drive and turns off BitLocker.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-off
platformId: e182fdc7-dae3-d140-4366-24811e307c4d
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
document_id: 5b2721cc-1232-36cf-b101-78c908744689
document_version_independent_id: 3b848fd1-3c24-751b-0583-021030d7a3c5
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/manage-bde-off.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/manage-bde-off
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/manage-bde-off.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/manage-bde-off.md
---

# manage-bde off

Decrypts the drive and turns off BitLocker. All key protectors are removed when decryption is complete.

## Syntax

```
manage-bde -off [<volume>] [-computername <name>] [{-?|/?}] [{-help|-h}]
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<volume>` | Specifies a drive letter followed by a colon, a volume GUID path, or a mounted volume. |
| -computername | Specifies that manage-bde.exe will be used to modify BitLocker protection on a different computer. You can also use **-cn** as an abbreviated version of this command. |
| `<name>` | Represents the name of the computer on which to modify BitLocker protection. Accepted values include the computer's NetBIOS name and the computer's IP address. |
| -? or /? | Displays brief Help at the command prompt. |
| -help or -h | Displays complete Help at the command prompt. |

### Examples

To turn off BitLocker on drive C, type:

```
manage-bde -off C:
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [manage-bde on command](manage-bde-on)
- [manage-bde pause command](manage-bde-pause)
- [manage-bde resume command](manage-bde-resume)
- [manage-bde command](manage-bde)