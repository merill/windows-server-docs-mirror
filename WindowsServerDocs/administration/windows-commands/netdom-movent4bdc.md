---
title: Netdom movent4bdc | Microsoft Learn
description: Netdom movent4bdc is a command-line utility that renames a Windows NT 4.0 backup domain controller in Windows Server.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netdom-movent4bdc
platformId: d3c70f39-0b35-65e9-1d83-7ddd7b7bd29e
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
ms.date: 2025-06-09T00:00:00Z
document_id: 0214a5e7-babb-53a1-eb88-b5083f04619a
document_version_independent_id: 0214a5e7-babb-53a1-eb88-b5083f04619a
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/netdom-movent4bdc.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/netdom-movent4bdc
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/netdom-movent4bdc.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/netdom-movent4bdc.md
---

# Netdom movent4bdc

The `netdom movent4bdc` command renames a Windows NT 4.0 backup domain controller (DC). It's available if you have the Active Directory Domain Services (AD DS) server role installed. It's also available if you install the AD DS tools that are part of the Remote Server Administration Tools (RSAT). To use `netdom movent4bdc`, you must run the command from an elevated command prompt.

This command is specific to legacy Windows Server operating systems.

## Syntax

```
netdom movent4bdc machine [/Domain:domain] [/Reboot[:Time in seconds]]
```

## Parameters

| Parameter | Description |
| --- | --- |
| `<machine>` | Specifies the name of the backup DC that you want to rename. |
| `/domain:<Domain>` | Specifies the new name of the domain. |
| `/reboot:<seconds>` | Shuts down the computer and automatically reboots after the move operation completes. The *seconds* value is the number of seconds before automatic shutdown. The default is **20** seconds. |
| `help` | `/?` | Displays help at the command prompt. |

## Examples

To rename **OldBDC** to **NewBDC** for the domain **reskita**, run the following command:

```cmd
netdom movent4bdc oldbdc newbdc /domain:reskita
```