---
title: logman create cfg | Microsoft Learn
description: Reference article for the logman create cfg command, which creates a configuration data collector.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/logman-create-cfg
platformId: 55a7bcbc-bad5-aeb2-f35d-9bf7757fac13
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
document_id: 1086a0b0-14dc-7a4e-b6d1-178759ee526f
document_version_independent_id: db016687-52d6-e4d6-5339-ebc8ad3576df
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/logman-create-cfg.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/logman-create-cfg
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/logman-create-cfg.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/logman-create-cfg.md
---

# logman create cfg

Creates a configuration data collector.

## Syntax

```
logman create cfg <[-n] <name>> [options]
```

### Parameters

| Parameter | Description |
| --- | --- |
| -s `<computer name>` | Performs the command on the specified remote computer. |
| -config `<value>` | Specifies the settings file containing command options. |
| [-n] `<name>` | Name of the target object. |
| -[-]u `<user [password]>` | Specifies the user to Run As. Entering a \* for the password produces a prompt for the password. The password is not displayed when you type it at the password prompt. |
| -m `<[start] [stop] [[start] [stop] [...]]>` | Changes to manual start or stop instead of a scheduled begin or end time. |
| -rf `<[[hh:]mm:]ss>` | Runs the data collector for the specified period of time. |
| -b `<M/d/yyyy h:mm:ss[AM|PM]>` | Begins collecting data at the specified time. |
| -e `<M/d/yyyy h:mm:ss[AM|PM]>` | Ends data collection at the specified time. |
| -si `<[[hh:]mm:]ss>` | Specifies the sample interval for performance counter data collectors. |
| -o `<path|dsn!log>` | Specifies the output log file or the DSN and log set name in a SQL database. |
| -[-]r | Repeats the data collector daily at the specified begin and end times. |
| -[-]a | Appends an existing log file. |
| -[-]ow | Overwrites an existing log file. |
| -[-]v `<nnnnnn|mmddhhmm>` | Attaches file versioning information to the end of the log file name. |
| -[-]rc `<task>` | Runs the command specified each time the log is closed. |
| -[-]max `<value>` | Maximum log file size in MB or maximum number of records for SQL logs. |
| -[-]cnf `<[[hh:]mm:]ss>` | When time is specified, creates a new file when the specified time has elapsed. When time is not specified, creates a new file when the maximum size is exceeded. |
| -y | Answers yes to all questions without prompting. |
| -[-]ni | Enables (-ni) or disable (-ni) network interface query. |
| -reg `<path [path [...]]>` | Specifies registry value(s) to collect. |
| -mgt `<query [query [...]]>` | Specifies WMI object(s) to collect using SQL query language. |
| -ftc `<path [path [...]]>` | Specifies the full path to the file(s) to collect. |
| /? | Displays context-sensitive help. |

#### Remarks

- Where [-] is listed, adding an extra hyphen (-) negates the option.

### Examples

To create a configuration data collector called cfg\_log, using the registry key `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\Currentverion\`, type:

```
logman create cfg cfg_log -reg HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\Currentverion\\
```

To create a configuration data collector called cfg\_log, which records all WMI objects from `root\wmi` in the database column `MSNdis_Vendordriverversion`, type:

```
logman create cfg cfg_log -mgt root\wmi:select * FROM MSNdis_Vendordriverversion
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [logman update cfg command](logman-update-cfg)
- [logman command](logman)