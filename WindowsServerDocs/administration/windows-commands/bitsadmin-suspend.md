---
title: bitsadmin suspend | Microsoft Learn
description: Reference article for the bitsadmin suspend command, which suspends the specified job.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-suspend
platformId: 586b1cbe-7559-6ed7-b20e-b72b5405bd69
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
document_id: 82dab836-b221-612a-74fd-9b05bffda661
document_version_independent_id: 4eaf710e-5789-a6e8-6d11-8573a2ef91cc
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-suspend.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-suspend
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-suspend.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-suspend.md
---

# bitsadmin suspend

Suspends the specified job. If you suspended your job by mistake, you can use the [bitsadmin resume](bitsadmin-resume) switch to restart the job.

## Syntax

```
bitsadmin /suspend <job>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |

## Example

To suspend the job named *myDownloadJob*:

```
bitsadmin /suspend myDownloadJob
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin resume command](bitsadmin-resume)
- [bitsadmin command](bitsadmin)