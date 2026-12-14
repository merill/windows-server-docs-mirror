---
title: dcgpofix | Microsoft Learn
description: Reference article for the dcgpofix command, which recreates the default Group Policy Objects (GPOs) for a domain.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcgpofix
platformId: 5487b18a-aacd-0a9b-284c-8c7da1f71e5a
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
ms.date: 2024-04-16T00:00:00Z
document_id: 4b169b25-a020-f0cd-1d94-fc1e6c4741af
document_version_independent_id: d008e02b-2e6b-5038-e36b-cbcbc4fa8b37
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/dcgpofix.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/dcgpofix
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/dcgpofix.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/dcgpofix.md
---

# dcgpofix

Recreates the default Group Policy Objects (GPOs) for a domain. To get to the Group Policy Management Console (GPMC), you must install Group Policy Management as a feature through Server Manager. `Dcgpofix.exe` is included with Windows Server and is located in the `C:\Windows\system32\` folder.

`Dcgpofix.exe` restores only the policy settings that are contained in the Default Domain Policy GPO and Default Domain Controller GPO. `Dcgpofix.exe` doesn't restore other GPOs that administrators create, it's only intended for disaster recovery of the default GPOs.

Important

As a best practice, you should configure the Default Domain Policy GPO only to manage the default **Account Policies** settings, Password Policy, Account Lockout Policy, and Kerberos Policy. Additionally, you should configure the Default Domain Controllers Policy GPO only to set user rights and audit policies.

## Syntax

```
dcgpofix [/ignoreschema] [/target: {domain | dc | both}] [/?]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /ignoreschema | Ignores the version of the Active Directory schema when you run this command. Otherwise, the command only works on the same schema version as the Windows version in which the command was shipped. |
| `/target {domain | dc | both` | Specifies whether to target the Default Domain policy, the Default Domain Controllers policy, or both types of policies. |
| /? | Displays Help at the command prompt. |

## Examples

To manage the default **Account Policies** settings, Password Policy, Account Lockout Policy, and Kerberos Policy, while ignoring the Active Directory schema version, type:

```
dcgpofix /ignoreschema /target:domain
```

To configure the Default Domain Controllers Policy GPO only to set user rights and audit policies, while ignoring the Active Directory schema version, type:

```
dcgpofix /ignoreschema /target:dc
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)