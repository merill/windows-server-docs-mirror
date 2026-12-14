---
title: get-ImageFile | Microsoft Learn
description: Reference article for get-ImageFile, which retrieves information about the images contained in a Windows Image (.wim) file.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wdsutil-get-imagefile
platformId: dc2dd800-d618-253b-d859-30f8fdbcac6e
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
document_id: 69ace54e-bea2-f2b8-02d8-f7bfd890e2b6
document_version_independent_id: 50aa1722-467f-4c28-7c1a-aa94f7bd6992
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/wdsutil-get-imagefile.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/wdsutil-get-imagefile
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/wdsutil-get-imagefile.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/wdsutil-get-imagefile.md
---

# get-ImageFile

Retrieves information about the images contained in a Windows Image (.wim) file.

## Syntax

```
wdsutil [Options] /Get-ImageFile /ImageFile:<wim file path> [/Detailed]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /ImageFile:&lt;WIM file path&gt; | Specifies the full path and file name of the .wim file. |
| [/Detailed] | Returns all image metadata from each image. If this option is not used, the default behavior is to return only the image name, description, and file name. |

## Examples

To view information about an image, type:

```
wdsutil /Get-ImageFile /ImageFile:C:\temp\install.wim
```

To view detailed information, type:

```
wdsutil /Verbose /Get-ImageFile /ImageFile:\\Server\Share\My Folder \install.wim /Detailed
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)