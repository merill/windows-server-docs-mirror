---
title: ftp rmdir | Microsoft Learn
description: Reference article for the ftp rmdir command, which deletes a root directory.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-rmdir
platformId: ba451328-2fbe-e78b-7f7f-b3a27496c054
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
document_id: 4da9d45b-379b-583f-d64e-6b9de0fdad53
document_version_independent_id: d385e0e4-82ae-ff5d-bd53-cc8798ff0dcd
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-rmdir.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-rmdir
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-rmdir.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-rmdir.md
---

# ftp rmdir

Deletes a remote directory.

## Syntax

```
rmdir <directory>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<directory>` | Specifies the name of the remote directory to delete. |

### Examples

To delete the *pictures* remote directory, type:

```
rmdir pictures
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)