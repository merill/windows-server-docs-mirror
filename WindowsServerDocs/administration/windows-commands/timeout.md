---
title: timeout | Microsoft Learn
description: Reference article for the timeout command, which pauses the command processor for the specified number of seconds.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/timeout
platformId: 877a9ea4-a06d-cb01-1899-3b77f1e85b05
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
document_id: cac8c242-eb47-2c37-050c-96d5880ae38f
document_version_independent_id: aa146643-e0d1-98fb-011c-fa1fc695d83d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/timeout.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/timeout
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/timeout.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/timeout.md
---

# timeout

Pauses the command processor for the specified number of seconds. This command is typically used in batch files.

## Syntax

```
timeout /t <timeoutinseconds> [/nobreak]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /t `<timeoutinseconds>` | Specifies the decimal number of seconds (between -1 and 99999) to wait before the command processor continues processing. The value **-1** causes the computer to wait indefinitely for a keystroke. |
| /nobreak | Specifies to ignore user key strokes. |
| /? | Displays help at the command prompt. |

#### Remarks

- A user keystroke resumes the command processor execution immediately, even if the timeout period has not expired.
- When used in conjunction with the resource kit's **Sleep** tool, **timeout** is similar to the **pause** command.

## Examples

To pause the command processor for ten seconds, type:

```
timeout /t 10
```

To pause the command processor for 100 seconds and ignore any keystroke, type:

```
timeout /t 100 /nobreak
```

To pause the command processor indefinitely until a key is pressed, type:

```
timeout /t -1
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)