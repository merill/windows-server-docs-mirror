---
title: bitsadmin gettemporaryname | Microsoft Learn
description: Reference article for the bitsadmin gettemporaryname command, which reports the temporary filename of the given file within the job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-gettemporaryname
platformId: 225a02b5-8ac2-b8cb-010a-dad8cb0ea002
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
document_id: 6ba062be-4c0b-12a0-c860-141d85031a0e
document_version_independent_id: 336aa622-c794-a9ad-2d19-0b136c674c6c
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-gettemporaryname.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-gettemporaryname
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-gettemporaryname.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-gettemporaryname.md
---

# bitsadmin gettemporaryname

Reports the temporary filename of the given file within the job.

## Syntax

```
bitsadmin /gettemporaryname <job> <file_index>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| file\_index | Starts from 0. |

## Examples

To report the temporary filename of file 2 for the job named *myDownloadJob*:

```
bitsadmin /gettemporaryname myDownloadJob 1
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)