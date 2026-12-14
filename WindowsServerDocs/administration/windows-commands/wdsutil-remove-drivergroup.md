---
title: remove-DriverGroup | Microsoft Learn
description: Reference article for remove-DriverGroup, which removes a driver group from a server.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wdsutil-remove-drivergroup
platformId: a828d283-4a62-94e0-fa68-227e447ecf43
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
document_id: dfbfde60-09f0-ee86-1f97-d524eb1ec0bd
document_version_independent_id: 04faf643-3f08-f0bd-1ed0-59b118b3abde
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/wdsutil-remove-drivergroup.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/wdsutil-remove-drivergroup
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/wdsutil-remove-drivergroup.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/wdsutil-remove-drivergroup.md
---

# remove-DriverGroup

Removes a driver group from a server.

## Syntax

```
wdsutil /Remove-DriverGroup /DriverGroup:<Group Name> [/Server:<Server name>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /DriverGroup:&lt;Group Name&gt; | Specifies the name of the driver group to remove. |
| [/Server:&lt;Server name&gt;] | Specifies the name of the server. This can be the NetBIOS name or the FQDN. If a server name is not specified, the local server is used. |

## Examples

To remove a driver group, type one of the following:

```
wdsutil /Remove-DriverGroup /DriverGroup:PrinterDrivers
```

```
wdsutil /Remove-DriverGroup /DriverGroup:PrinterDrivers /Server:MyWdsServer
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)