---
title: ksetup getenctypeattr | Microsoft Learn
description: Reference article for the ksetup getenctypeattr command, which retrieves the encryption type attribute for the domain.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ksetup-getenctypeattr
platformId: 18a749f3-4bdb-0336-86dd-090a96b8d0b6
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
document_id: 772620a9-9488-48f8-1237-84b852bbc20a
document_version_independent_id: 9f0f4a07-648f-904e-0edc-5b4241255d82
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ksetup-getenctypeattr.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ksetup-getenctypeattr
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ksetup-getenctypeattr.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ksetup-getenctypeattr.md
---

# ksetup getenctypeattr

Retrieves the encryption type attribute for the domain. A status message is displayed upon successful or failed completion.

You can view the encryption type for the Kerberos ticket-granting ticket (TGT) and the session key, by running the **klist** command and viewing the output. You can set the domain to connect to and use, by running the `ksetup /domain <domainname>` command.

## Syntax

```
ksetup /getenctypeattr <domainname>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<domainname>` | Name of the domain to which you want to establish a connection. Use the fully-qualified domain name or a simple form of the name, such as corp.contoso.com or contoso. |

### Examples

To verify the encryption type attribute for the domain, type:

```
ksetup /getenctypeattr mit.contoso.com
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [klist command](klist)
- [ksetup command](ksetup)
- [ksetup domain command](ksetup-domain)
- [ksetup addenctypeattr command](ksetup-addenctypeattr)
- [ksetup setenctypeattr command](ksetup-setenctypeattr)
- [ksetup delenctypeattr command](ksetup-delenctypeattr)