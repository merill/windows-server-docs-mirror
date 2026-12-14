---
title: manage-bde -pause | Microsoft Learn
description: Reference article for the manage-bde -pause command, which pauses BitLocker encryption or decryption.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-pause
platformId: 72a3d3cd-6471-df5d-8a4c-921d858a8a70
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
document_id: a26f7d30-dde1-aed4-c476-cdb2e6629495
document_version_independent_id: aea33249-0859-932a-d556-390efe1b5a47
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/manage-bde-pause.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/manage-bde-pause
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/manage-bde-pause.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/manage-bde-pause.md
---

# manage-bde -pause

Pauses BitLocker encryption or decryption.

## Syntax

```
manage-bde -pause [<volume>] [-computername <name>] [{-?|/?}] [{-help|-h}]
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

To pause BitLocker encryption on drive C, type:

```Output
manage-bde -pause C:
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [manage-bde on command](manage-bde-on)
- [manage-bde off command](manage-bde-off)
- [manage-bde resume command](manage-bde-resume)
- [manage-bde command](manage-bde)