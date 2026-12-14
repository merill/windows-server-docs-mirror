---
title: wdsutil get-imagegroup | Microsoft Learn
description: Reference article for wdsutil get-imagegroup, which retrieves information about an image group and the images in it.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wdsutil-get-imagegroup
platformId: 9d77ed51-5f5b-6694-8e09-365a71b9f0e6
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
document_id: 89519eae-1b0d-9d59-4d24-b722acf7a430
document_version_independent_id: 6c950d8c-350c-c7ea-cb35-93308e5cf1df
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/wdsutil-get-imagegroup.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/wdsutil-get-imagegroup
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/wdsutil-get-imagegroup.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/wdsutil-get-imagegroup.md
---

# wdsutil get-imagegroup

Retrieves information about an image group and the images within it.

## Syntax

```
wdsutil [Options] /Get-ImageGroup ImageGroup:<Image group name> [/Server:<Server name>] [/detailed]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /ImageGroup:&lt;Image group name&gt; | Specifies the name of the image group. |
| [/Server:&lt;Server name&gt;] | Specifies the name of the server. This can be either the NetBIOS name or the fully qualified domain name (FQDN). If no server name is specified, the local server will be used. |
| [/detailed] | Returns the image metadata for each image. If this parameter is not use, the default behavior is to return only the image name, description, and file name. |

## Examples

To view information about an image group, type:

```
wdsutil /Get-ImageGroup ImageGroup:ImageGroup1
```

To view information including metadata, type:

```
wdsutil /verbose /Get-ImageGroup ImageGroup:ImageGroup1 /Server:MyWDSServer /detailed
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [wdsutil add-imagegroup command](wdsutil-add-imagegroup)
- [wdsutil get-allimagegroups command](wdsutil-get-allimagegroups)
- [wdsutil remove-imagegroup command](wdsutil-remove-imagegroup)
- [wdsutil set-imagegroup command](wdsutil-set-imagegroup)