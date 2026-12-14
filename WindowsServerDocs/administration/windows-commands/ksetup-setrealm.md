---
title: ksetup setrealm | Microsoft Learn
description: Reference article for the ksetup setrealm command, which sets the name of a Kerberos realm.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ksetup-setrealm
platformId: 6f9f0f72-eb57-fc72-b9a3-8c9a21fdb443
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
document_id: fda30bce-9367-0d07-fbfa-a477a4fa045f
document_version_independent_id: 8e591823-dd24-f761-2f57-24b7ee3447bd
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ksetup-setrealm.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ksetup-setrealm
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ksetup-setrealm.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ksetup-setrealm.md
---

# ksetup setrealm

Sets the name of a Kerberos realm.

Important

Setting the Kerberos realm on a domain controller isn't supported. Attempting to do so causes a warning and a command failure.

## Syntax

```
ksetup /setrealm <DNSdomainname>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<DNSdomainname>` | Specifies the uppercase DNS name, such as CORP.CONTOSO.COM. You can use the fully-qualified domain name or a simple form of the name. If you don't use uppercase for the DNS name, you'll be asked for verification to continue. |

### Examples

To set the realm of this computer to a specific domain name, and to restrict access by a non-domain controller just to the CONTOSO Kerberos realm, type:

```
ksetup /setrealm CONTOSO
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [ksetup command](ksetup)
- [ksetup removerealm](ksetup-removerealm)