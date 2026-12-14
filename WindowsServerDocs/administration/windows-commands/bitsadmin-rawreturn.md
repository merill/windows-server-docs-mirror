---
title: bitsadmin rawreturn | Microsoft Learn
description: Reference article for the bitsadmin rawreturn command that returns data suitable for parsing.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bitsadmin-rawreturn
platformId: 6596c46c-2e19-cea8-a3b0-3279206262cb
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
ms.date: 2023-04-01T00:00:00Z
document_id: c2700c4f-e8e0-0c6d-565b-924e2262a121
document_version_independent_id: 8eb38330-9b85-e393-83dd-b2fd693ffe71
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bitsadmin-rawreturn.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bitsadmin-rawreturn
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bitsadmin-rawreturn.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bitsadmin-rawreturn.md
---

# bitsadmin rawreturn

Applies to: Windows Server (All supported versions)

The bitsadmin rawreturn command returns data suitable for parsing. Typically, you use this command with the **/create** and **/get**\* switches to receive only the value. You must specify this switch before other switches.

Note

This command strips newline characters and formatting from the output.

## Syntax

```
bitsadmin /rawreturn
```

## Examples

To retrieve the raw data for the state of the job named *myDownloadJob*:

```
bitsadmin /rawreturn /getstate myDownloadJob
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [bitsadmin command](bitsadmin)