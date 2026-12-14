---
title: wdsutil remove-namespace | Microsoft Learn
description: Reference article for wdsutil remove-namespace, which removes a custom namespace.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wdsutil-remove-namespace
platformId: e4e6e639-49c9-b503-a63d-c1c320759025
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
document_id: 04b0be20-ac40-8d50-a41b-eff2e34f5f92
document_version_independent_id: 1dd0deb2-7f45-d8a0-65ce-f03160daabd1
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/wdsutil-remove-namespace.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/wdsutil-remove-namespace
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/wdsutil-remove-namespace.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/wdsutil-remove-namespace.md
---

# wdsutil remove-namespace

Removes a custom namespace.

## Syntax

```
wdsutil /remove-Namespace /Namespace:<Namespace name> [/Server:<Server name>] [/force]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /Namespace:&lt;Namespace name&gt; | Specifies the name of the namespace. This is not the friendly name, and it must be unique.<br>- **Deployment Server role service**: The syntax for namespace name is /Namespace:WDS:&lt;ImageGroup&gt;/&lt;ImageName&gt;/&lt;Index&gt;. For example: **WDS:ImageGroup1/install.wim/1**- **Transport Server role service**: This value must match the name given to the namespace when it was created on the server. |
| [/Server:&lt;Server name&gt;] | Specifies the name of the server. This can be the NetBIOS name or the fully qualified domain name (FQDN). If no server name is specified, the local server is used. |
| [/force] | removes the namespace immediately and terminates all clients. Note that unless you specify **/force**, existing clients can complete the transfer, but new clients are not able to join. |

## Examples

To stop a namespace (current clients can complete the transfer but new clients are not able to join), type:

```
wdsutil /remove-Namespace /Namespace:Custom Auto 1
```

To force termination of all clients, type:

```
wdsutil /remove-Namespace /Server:MyWDSServer /Namespace:Custom Auto 1 /force
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [wdsutil get-allnamespaces command](wdsutil-get-allnamespaces)
- [wdsutil new-namespace command](wdsutil-new-namespace)
- [wdsutil start-namespace command](wdsutil-start-namespace)