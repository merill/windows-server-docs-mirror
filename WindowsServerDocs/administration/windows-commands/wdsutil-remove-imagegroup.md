---
title: wdsutil remove-imagegroup | Microsoft Learn
description: Reference article for wdsutil remove-imagegroup, which removes an image group from a server.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wdsutil-remove-imagegroup
platformId: 49790c18-834d-d826-e4b1-afb43ba9d7a2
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
document_id: 4e376462-951d-c9db-ad08-dafd4f4378cc
document_version_independent_id: afc4747d-187f-3ebb-d2e7-d8205eecdbc4
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/wdsutil-remove-imagegroup.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/wdsutil-remove-imagegroup
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/wdsutil-remove-imagegroup.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/wdsutil-remove-imagegroup.md
---

# wdsutil remove-imagegroup

Removes an image group from a server.

## Syntax

```
wdsutil [Options] /remove-ImageGroup Group:<Image group name> [/Server:<Server name>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| imagegroup:&lt;Image group name&gt; | Specifies the name of the image group to be removed |
| [/Server:&lt;Server name&gt;] | Specifies the name of the server. This can be either the NetBIOS name or the fully qualified domain name (FQDN). If no server name is specified, the local server will be used. |

## Examples

To remove the image group, type one of the following:

```
wdsutil /remove-ImageGroumediaGroup:ImageGroup1
wdsutil /verbose /remove-ImageGroumediaGroup:My Image Group /Server:MyWDSServer
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [wdsutil add-imagegroup command](wdsutil-add-imagegroup)
- [wdsutil get-allimagegroups command](wdsutil-get-allimagegroups)
- [wdsutil get-imagegroup command](wdsutil-get-imagegroup)
- [wdsutil set-imagegroup command](wdsutil-set-imagegroup)