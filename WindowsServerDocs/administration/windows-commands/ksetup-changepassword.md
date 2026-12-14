---
title: ksetup changepassword | Microsoft Learn
description: Reference article for the ksetup changepassword command, which uses the Key Distribution Center (KDC) password (kpasswd) value to change the password of the logged-on user.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ksetup-changepassword
platformId: 01c5dd47-8f9f-9dff-b983-61999121957c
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
document_id: fc2ce838-fb98-a6dd-9eb8-93169446c223
document_version_independent_id: 329a80fa-ba5d-3f98-154a-424f836b186d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ksetup-changepassword.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ksetup-changepassword
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ksetup-changepassword.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ksetup-changepassword.md
---

# ksetup changepassword

Uses the Key Distribution Center (KDC) password (kpasswd) value to change the password of the logged-on user. The output of the command informs you of the success or failure status.

You can check whether the **kpasswd** is set, by running the `ksetup /dumpstate` command and viewing the output.

## Syntax

```
ksetup /changepassword <oldpassword> <newpassword>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<oldpassword>` | Specifies the logged-on user's existing password. |
| `<newpassword>` | Specifies the logged on user's new password. This password must meet all the password requirements set on this computer. |

#### Remarks

- If the user account isn't found in the current domain, the system will ask you to supply the domain name where the user account resides.
- If you want to force a password change at next logon, this command allows the use of the asterisk (\*) so the user will be prompted for a new password.

### Examples

To change the password of a user who is currently logged on to this computer in this domain, type:

```
ksetup /changepassword Pas$w0rd Pa$$w0rd
```

To change the password of a user who is currently logged on in the Contoso domain, type:

```
ksetup /domain CONTOSO /changepassword Pas$w0rd Pa$$w0rd
```

To force the currently logged on user to change the password at the next logon, type:

```
ksetup /changepassword Pas$w0rd *
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [ksetup command](ksetup)
- [ksetup dumpstate command](ksetup-dumpstate)
- [ksetup addkpasswd command](ksetup-addkpasswd)
- [ksetup delkpasswd command](ksetup-delkpasswd)
- [ksetup dumpstate command](ksetup-dumpstate)