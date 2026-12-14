---
title: logman import and logman export | Microsoft Learn
description: Reference article for logman import and logman export, which imports a Data Collector Set from an XML file, or exports a Data Collector Set to an XML file.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/logman-import-export
platformId: 5d465085-e8fb-5903-5e4f-8705e40162d0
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
document_id: 229d8be7-01db-17d8-c9f7-7300c84604d2
document_version_independent_id: 39f3aa84-ad5f-a4f5-f7a7-e69d0db38a4b
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/logman-import-export.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/logman-import-export
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/logman-import-export.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/logman-import-export.md
---

# logman import and logman export

Imports a Data Collector Set from an XML file, or exports a Data Collector Set to an XML file.

## Syntax

```
logman import <[-n] <name> <-xml <name> [options]
logman export <[-n] <name> <-xml <name> [options]
```

### Parameters

| Parameter | Description |
| --- | --- |
| -s `<computer name>` | Perform the command on the specified remote computer. |
| -config `<value>` | Specifies the settings file containing command options. |
| [-n] `<name>` | Name of the target object. |
| -xml `<name>` | Name of the XML file to import or export. |
| -ets | Sends commands to Event Trace Sessions directly without saving or scheduling. |
| -[-]u `<user [password]>` | Specifies the user to Run As. Entering an `*` for the password produces a prompt for the password. The password is not displayed when you type it at the password prompt. |
| -y | Answers yes to all questions without prompting. |
| /? | Displays context-sensitive help. |

### Examples

To import the XML file *c:\windows\perf\_log.xml* from the computer *server\_1* as a data collector set called *perf\_log*, type:

```
logman import perf_log -s server_1 -xml c:\windows\perf_log.xml
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [logman command](logman)