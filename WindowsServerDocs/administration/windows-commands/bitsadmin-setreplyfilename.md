---
title: bitsadmin setreplyfilename | Microsoft Learn
description: Reference article for the bitsadmin setreplyfilename command, which specifies the path of the file that contains the server upload-reply.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-setreplyfilename
platformId: de33b03b-eb15-d4a7-d3a2-d4eae10c3b91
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
document_id: 14c2236f-9e2d-6c95-519e-1a9e1c45c726
document_version_independent_id: 4491cac6-9e73-31cb-698d-2bf9f5da988f
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-setreplyfilename.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-setreplyfilename
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-setreplyfilename.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-setreplyfilename.md
---

# bitsadmin setreplyfilename

Specifies the path of the file that contains the server upload-reply.

Note

This command isn't supported by BITS 1.2 and earlier.

## Syntax

```
bitsadmin /setreplyfilename <job> <file_path>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| file\_path | Location to put the server upload-reply. |

## Examples

To set the upload-reply filename file path for the job named *myDownloadJob*:

```
bitsadmin /setreplyfilename myDownloadJob c:\upload-reply
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)