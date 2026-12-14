---
title: bitsadmin setdescription | Microsoft Learn
description: Reference article for the bitsadmin setdescription command, which sets the description of the specified job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-setdescription
platformId: 242bfeca-eaf8-e407-5423-a198be3317a8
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
document_id: 899dd594-6a29-cfa0-5ed8-f2c5b95b4490
document_version_independent_id: 6ddfb07a-bf0e-c294-51d0-4ca68eea3602
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-setdescription.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-setdescription
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-setdescription.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-setdescription.md
---

# bitsadmin setdescription

Sets the description for the specified job.

## Syntax

```
bitsadmin /setdescription <job> <description>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| description | Text used to describe the job. |

## Examples

To retrieve the description for the job named *myDownloadJob*:

```
bitsadmin /setdescription myDownloadJob music_downloads
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)