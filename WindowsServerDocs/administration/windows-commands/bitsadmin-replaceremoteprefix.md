---
title: bitsadmin replaceremoteprefix | Microsoft Learn
description: Reference article for the bitsadmin replaceremoteprefix command, which changes the remote URL for all files in the job from *oldprefix* to *newprefix*, as necessary.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-replaceremoteprefix
platformId: 712800ef-e9de-91da-6003-341d52aa526c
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
document_id: 91dd50ea-ba61-73f2-4fca-42efa26dbc4b
document_version_independent_id: 37417571-eb07-1b68-8c40-ca153683fd2a
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-replaceremoteprefix.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-replaceremoteprefix
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-replaceremoteprefix.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-replaceremoteprefix.md
---

# bitsadmin replaceremoteprefix

Changes the remote URL for all files in the job from *oldprefix* to *newprefix*, as necessary.

## Syntax

```
bitsadmin /replaceremoteprefix <job> <oldprefix> <newprefix>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| oldprefix | Existing URL prefix. |
| newprefix | New URL prefix. |

## Examples

To change the remote URL for all files in job named *myDownloadJob*, from *http://stageserver* to *http://prodserver*.

```
bitsadmin /replaceremoteprefix myDownloadJob http://stageserver http://prodserver
```

## Additional information

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)