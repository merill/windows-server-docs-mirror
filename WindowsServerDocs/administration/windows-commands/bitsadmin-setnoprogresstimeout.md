---
title: bitsadmin setnoprogresstimeout | Microsoft Learn
description: Reference article for the bitsadmin setnoprogresstimeout command, which sets the length of time, in seconds, that the service tries to transfer the file after a transient error occurs.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-setnoprogresstimeout
platformId: a16a72e6-8162-ba68-6368-3b106c7875da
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
document_id: 3ade7c24-f857-013b-4044-4cd7e4e3e691
document_version_independent_id: d22969eb-ab7b-4c48-c6f6-cdb29dcdce70
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-setnoprogresstimeout.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-setnoprogresstimeout
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-setnoprogresstimeout.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-setnoprogresstimeout.md
---

# bitsadmin setnoprogresstimeout

Sets the length of time, in seconds, that BITS tries to transfer the file after the first transient error occurs.

## Syntax

```
bitsadmin /setnoprogresstimeout <job> <timeoutvalue>
```

### Parameters

| Parameter | Description |
| --- | --- |
| job | The job's display name or GUID. |
| timeoutvalue | The length of time that BITS waits to transfer a file after the first error, in seconds. |

### Remarks

- The "no progress" timeout interval begins when the job encounters its first transient error.
- The timeout interval stops or resets when a byte of data is successfully transferred.
- If the "no progress" timeout interval exceeds the *timeoutvalue*, then the job is placed in a fatal error state.

## Examples

To set the "no progress" timeout value to 20 seconds, for the job named *myDownloadJob*:

```
bitsadmin /setnoprogresstimeout myDownloadJob 20
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)