---
title: bitsadmin getaclflags | Microsoft Learn
description: Reference article for the bitsadmin getaclflags command, which retrieves the access control list (ACL) propagations flags.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-getaclflags
platformId: 7b06983f-aada-da2e-4809-29afe1d4bb19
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
document_id: 4285c483-bce7-92a6-f57b-6f4d3b50a651
document_version_independent_id: 2d931757-5f58-79dd-8fd1-500fc7e1c15d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-getaclflags.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-getaclflags
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-getaclflags.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-getaclflags.md
---

# bitsadmin getaclflags

Retrieves the access control list (ACL) propagations flags, reflecting whether items are inherited by child objects.

## Syntax

```
bitsadmin /getaclflags <job>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |

### Remarks

Returns one or more of the following flag values:

- **o** - Copy owner information with file.
- **g** - Copy group information with file.
- **d** - Copy discretionary access control list (DACL) information with file.
- **s** - Copy system access control list (SACL) information with file.

## Examples

To retrieve the access control list propagation flags for the job named *myDownloadJob*:

```
bitsadmin /getaclflags myDownloadJob
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)