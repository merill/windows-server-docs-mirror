---
title: wdsutil remove-driverpackage | Microsoft Learn
description: Reference article for wdsutil remove-driverpackage, which removes a driver package from a server.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wdsutil-remove-driverpackage
platformId: 60cf28d0-6c00-8148-9f31-5d9c20a72092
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
document_id: 1daf733e-5bb7-c442-f6dd-4e9866cb9be3
document_version_independent_id: 54782bf2-29c6-db40-51ac-6dd4ff02fdf5
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/wdsutil-remove-driverpackage.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/wdsutil-remove-driverpackage
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/wdsutil-remove-driverpackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/wdsutil-remove-driverpackage.md
---

# wdsutil remove-driverpackage

Removes a driver package from a server.

## Syntax

```
wdsutil /remove-DriverPackage [/Server:<Server name>] {/DriverPackage:<Package Name> | /PackageId:<ID>}
```

### Parameters

| Parameter | Description |
| --- | --- |
| [/Server:&lt;Server name&gt;] | Specifies the name of the server. This can be the NetBIOS name or the FQDN. If a server name is not specified, the local server is used. |
| [/DriverPackage:&lt;Name&gt;] | Specifies the name of the driver package to remove. |
| [/PackageId:&lt;ID&gt;] | Specifies the Windows Deployment Services ID of the driver package to remove. You must specify the ID if the driver package cannot be uniquely identified by name. |

## Examples

To view information about the images, type one of the following:

```
wdsutil /remove-DriverPackage /PackageId:{4D36E972-E325-11CE-Bfc1-08002BE10318}
```

```
wdsutil /remove-DriverPackage /Server:MyWdsServer /DriverPackage:MyDriverPackage
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [wdsutil remove-driverpackages command](wdsutil-remove-driverpackages)