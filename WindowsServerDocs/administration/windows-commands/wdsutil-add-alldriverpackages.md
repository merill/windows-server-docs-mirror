---
title: wdsutil add-alldriverpackages | Microsoft Learn
description: Reference article for the wdsutil add-alldriverpackages command, which adds all driver packages that are stored in a folder to a server.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wdsutil-add-alldriverpackages
platformId: 7ea77321-72a1-c517-febc-df7b96dc1e66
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
document_id: 332b30f0-a8dd-8f7e-6ff7-420b83940f92
document_version_independent_id: b7609d72-6759-dbea-bd47-6c7bf97b8a43
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/wdsutil-add-alldriverpackages.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/wdsutil-add-alldriverpackages
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/wdsutil-add-alldriverpackages.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/wdsutil-add-alldriverpackages.md
---

# wdsutil add-alldriverpackages

Adds all driver packages that are stored in a folder to a server.

## Syntax

```
wdsutil /Add-AllDriverPackages /FolderPath:<folderpath> [/Server:<servername>] [/Architecture:{x86 | ia64 | x64}] [/DriverGroup:<groupname>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /FolderPath:`<folderpath>` | Specifies the full path to the folder that contains the .inf files for the driver packages. |
| [/Server:`<servername>`] | Specifies the name of the server. This can be the NetBIOS name or the FQDN. If no server name is specified, the local server is used. |
| [/Architecture:`{x86|ia64|x64}`] | Specifies the architecture type for the driver package. |
| [/DriverGroup:`<groupname>`] | Specifies the name of the driver group to which the packages should be added. |

## Examples

To add driver packages, type either:

```
wdsutil /verbose /Add-AllDriverPackages /FolderPath:C:\Temp\Drivers /Architecture:x86
```

```
wdsutil /Add-AllDriverPackages /FolderPath:C:\Temp\Drivers\Printers /DriverGroup:Printer Drivers
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Windows Deployment Services cmdlets](/en-us/powershell/module/wds)
- [Add-WdsDriverPackage](/en-us/powershell/module/wds/add-wdsdriverpackage)