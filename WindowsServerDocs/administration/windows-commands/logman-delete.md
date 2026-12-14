---
title: logman delete | Microsoft Learn
description: Reference article for the logman delete command, which deletes an existing data collector.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/logman-delete
platformId: 42ec8838-2842-fcf1-8357-bdbdc5f6ecc5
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
document_id: b358aa74-7fd4-0c64-69b9-fe2c264cf457
document_version_independent_id: b713a135-5228-6a3e-99ac-fee85ca83936
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/logman-delete.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/logman-delete
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/logman-delete.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/logman-delete.md
---

# logman delete

Deletes an existing data collector.

## Syntax

```
logman delete <[-n] <name>> [options]
```

### Parameters

| Parameter | Description |
| --- | --- |
| -s `<computer name>` | Performs the command on the specified remote computer. |
| -config `<value>` | Specifies the settings file containing command options. |
| [-n] `<name>` | Name of the target object. |
| -ets | Sends commands to Event Trace Sessions directly without saving or scheduling. |
| -[-]u `<user [password]>` | Specifies the user to Run As. Entering a \* for the password produces a prompt for the password. The password is not displayed when you type it at the password prompt. |
| /? | Displays context-sensitive help. |

### Examples

To delete the data collector *perf\_log*, type:

```
logman delete perf_log
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [logman command](logman)