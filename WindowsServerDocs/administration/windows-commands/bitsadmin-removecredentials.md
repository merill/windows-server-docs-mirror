---
title: bitsadmin removecredentials | Microsoft Learn
description: Reference article for the bitsadmin removecredentials command, which removes credentials from a job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-removecredentials
platformId: 2fa0b4a2-2e69-dfce-c5b9-d9b5b437f731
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
document_id: 0c0b0313-b5d4-beeb-8453-a7d46eb5cb38
document_version_independent_id: c03dbf3e-4bd4-6eb9-9b25-9e3b53d1c9d7
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-removecredentials.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-removecredentials
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-removecredentials.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-removecredentials.md
---

# bitsadmin removecredentials

Removes credentials from a job.

Note

This command isn't supported by BITS 1.2 and earlier.

## Syntax

```
bitsadmin /removecredentials <job> <target> <scheme>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| target | Use either **SERVER** or **PROXY**. |
| scheme | Use one of the following:<br>- **BASIC.** Authentication scheme where the user name and password are sent in clear-text to the server or proxy.<br>- **DIGEST.** A challenge-response authentication scheme that uses a server-specified data string for the challenge.<br>- **NTLM.** A challenge-response authentication scheme that uses the credentials of the user for authentication in a Windows network environment.<br>- **NEGOTIATE (also known as the Simple and Protected Negotiation protocol).** A challenge-response authentication scheme that negotiates with the server or proxy to determine which scheme to use for authentication. Examples are the Kerberos protocol and NTLM.<br>- **PASSPORT.** A centralized authentication service provided by Microsoft that offers a single logon for member sites. |

## Examples

To remove credentials from the job named *myDownloadJob*:

```
bitsadmin /removecredentials myDownloadJob SERVER BASIC
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)