---
title: ksetup addhosttorealmmap | Microsoft Learn
description: Reference article for the ksetup addhosttorealmmap command, which adds a service principal name (SPN) mapping between the stated host and the realm.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ksetup-addhosttorealmmap
platformId: f3fc9631-c448-c6fd-0976-dc26a283a852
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
document_id: 4e21a29b-ad56-2f49-c190-afb45c7e4a6a
document_version_independent_id: 2ec7fcfb-0504-d331-005b-acb2b14cbacd
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ksetup-addhosttorealmmap.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ksetup-addhosttorealmmap
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ksetup-addhosttorealmmap.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ksetup-addhosttorealmmap.md
---

# ksetup addhosttorealmmap

Adds a service principal name (SPN) mapping between the stated host and the realm. This command also allows you to map a host or multiple hosts that are sharing the same DNS suffix to the realm.

The mapping is stored in the registry, under **HKEY\_LOCAL\_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa\Kerberos\HostToRealm**.

## Syntax

```
ksetup /addhosttorealmmap <hostname> <realmname>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<hostname>` | The host name is the computer name, and it can be stated as the computer's fully qualified domain name. |
| `<realmname>` | The realm name is stated as an uppercase DNS name, such as CORP.CONTOSO.COM. |

### Examples

To map the host computer *IPops897* to the *CONTOSO* realm, type:

```
ksetup /addhosttorealmmap IPops897 CONTOSO
```

Check the registry to make sure the mapping occurred as intended.

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [ksetup command](ksetup)
- [ksetup delhosttorealmmap command](ksetup-delhosttorealmmap)