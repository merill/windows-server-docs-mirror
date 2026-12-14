---
title: bootcfg | Microsoft Learn
description: Reference article for the bootcfg command, which configures, queries, or changes Boot.ini file settings.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bootcfg
platformId: 601c3726-e777-4b60-eb8d-f1f405c9f172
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
document_id: df938686-02ee-ad5c-6ddd-59cdf57be947
document_version_independent_id: b6273508-8b73-08a9-b5a1-515e93733ce6
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bootcfg.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bootcfg
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bootcfg.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bootcfg.md
---

# bootcfg

Configures, queries, or changes Boot.ini file settings.

## Syntax

```
bootcfg <parameter> [arguments...]
```

### Parameters

| Parameter | Description |
| --- | --- |
| [bootcfg addsw](bootcfg-addsw) | Adds operating system load options for a specified operating system entry. |
| [bootcfg copy](bootcfg-copy) | Makes a copy of an existing boot entry, to which you can add command-line options. |
| [bootcfg dbg1394](bootcfg-dbg1394) | Configures 1394 port debugging for a specified operating system entry. |
| [bootcfg debug](bootcfg-debug) | Adds or changes the debug settings for a specified operating system entry. |
| [bootcfg default](bootcfg-default) | Specifies the operating system entry to designate as the default. |
| [bootcfg delete](bootcfg-delete) | Deletes an operating system entry in the [operating systems] section of the Boot.ini file. |
| [bootcfg ems](bootcfg-ems) | Enables the user to add or change the settings for redirection of the Emergency Management Services console to a remote computer. |
| [bootcfg query](bootcfg-query) | Queries and displays the [boot loader] and [operating systems] section entries from Boot.ini. |
| [bootcfg raw](bootcfg-raw) | Adds operating system load options specified as a string to an operating system entry in the [operating systems] section of the Boot.ini file. |
| [bootcfg rmsw](bootcfg-rmsw) | Removes operating system load options for a specified operating system entry. |
| [bootcfg timeout](bootcfg-timeout) | Changes the operating system time-out value. |