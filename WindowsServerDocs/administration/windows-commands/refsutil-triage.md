---
title: refsutil triage | Microsoft Learn
description: Reference article for the refsutil triage tool, which ensures data integrity and consistency by scrubbing the directory contents or global tables on a ReFS (Resilient File System) volume in Windows.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/refsutil-triage
platformId: c9812901-851c-23da-9ed6-7719a8b2e35f
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: windows-commands
ms.update-cycle: 1095-days
author: robinharwood
ms.author: roharwoo
ms.date: 2025-04-02T00:00:00Z
ms.topic: reference
document_id: a7814073-38cc-148f-c6ef-0b0a5f789d34
document_version_independent_id: a7814073-38cc-148f-c6ef-0b0a5f789d34
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/refsutil-triage.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/refsutil-triage
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/refsutil-triage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/refsutil-triage.md
---

# refsutil triage

The `refsutil triage` command is used to scrub directory contents or global tables on a ReFS (Resilient File System) volume, ensuring data integrity and consistency.

## Syntax

```
refsutil triage <drive> [/s <id>] [/g] [/v]
```

## Parameters

| Parameter | Description |
| --- | --- |
| `<drive>` | Specifies the target drive, either as a drive letter in the format `E:` or as a path to the volume's mount point. |
| `/s <id>` | Scrubs the directory specified by `<id>`, where `<id>` is the file identifier for the directory. This option scrubs all files within the specified directory. This parameter can't be used with the `/g` parameter. |
| `/g` | Scrubs the global tables of the volume. This parameter can't be used with the `/s <id>` parameter. |
| `/v` | Displays verbose output, providing detailed information during the scrubbing operation. |

## Examples

To perform a directory scrub on the directory with file ID `15100` on the D: drive, run the following command:

```
refsutil triage D: /s 15100
```

To perform a directory scrub on the directory with file ID `16040` on the D: drive with verbose output, run the following command:

```
refsutil triage D: /s 16040 /v
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)