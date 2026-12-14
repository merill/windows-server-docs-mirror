---
title: writer | Microsoft Learn
description: Reference article for the writer command, which verifies that a writer or component is included or excludes a writer or component from the backup or restore procedure.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/writer
platformId: 71d3c1b4-a67f-b409-113f-752d22670fbc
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
document_id: feae8aa0-7de4-9d1a-0dac-c7d451c8018d
document_version_independent_id: fd79b163-6c1a-f1b9-89c5-f4da8d69ad44
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/writer.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/writer
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/writer.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/writer.md
---

# writer

Verifies that a writer or component is included or excludes a writer or component from the backup or restore procedure. If used without parameters, **writer** displays help at the command prompt.

## Syntax

```
writer verify [writer> | <component>]
writer exclude [<writer> | <component>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| verify | Verifies that the specified writer or component is included in the backup or restore procedure. The backup or restore procedure will fail if the writer or component is not included. |
| exclude | Excludes the specified writer or component from the backup or restore procedure. |

## Examples

To verify a writer by specifying its GUID (for this example, 4dc3bdd4-ab48-4d07-adb0-3bee2926fd7f), type:

```
writer verify {4dc3bdd4-ab48-4d07-adb0-3bee2926fd7f}
```

To exclude a writer with the name *System Writer*, type:

```
writer exclude System Writer
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)