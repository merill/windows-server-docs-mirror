---
title: bitsadmin getnotifycmdline | Microsoft Learn
description: Reference article for the bitsadmin getnotifycmdline command, which retrieves the command-line command that is run when the job finishes transferring data.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-getnotifycmdline
platformId: 817323d0-b19d-b234-32a8-a0e5eba23e9b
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
document_id: f9907bc9-8f2a-eec7-5bf2-40ebdff12057
document_version_independent_id: 5d5a13d4-79da-31e4-2b00-d6eaca68390d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-getnotifycmdline.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-getnotifycmdline
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-getnotifycmdline.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-getnotifycmdline.md
---

# bitsadmin getnotifycmdline

Retrieves the command-line command to run after the specified job finishes transferring data.

Note

This command isn't supported by BITS 1.2 and earlier.

## Syntax

```
bitsadmin /getnotifycmdline <job>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |

## Examples

To retrieve the command-line command used by the service when the job named *myDownloadJob* completes.

```
bitsadmin /getnotifycmdline myDownloadJob
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)