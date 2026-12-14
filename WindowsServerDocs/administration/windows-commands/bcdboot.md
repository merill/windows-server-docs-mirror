---
title: bcdboot | Microsoft Learn
description: Reference article for the bcdboot command, which quickly set up a system partition, or repair the boot environment located on the system partition.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdboot
platformId: ec77bbeb-571a-5382-06c2-b3aa6b6aec00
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
document_id: a288353c-cce4-82dc-1285-6857758b0166
document_version_independent_id: dfb4d079-d860-d4fd-b93c-47bbcdc0fb85
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/bcdboot.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/bcdboot
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/bcdboot.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/bcdboot.md
---

# bcdboot

Enables you to quickly set up a system partition, or to repair the boot environment located on the system partition. The system partition is set up by copying a simple set of Boot Configuration Data (BCD) files to an existing empty partition.

## Syntax

```
bcdboot <source> [/l] [/s]
```

### Parameters

| Parameter | Description |
| --- | --- |
| source | Specifies the location of the Windows directory to use as the source for copying boot environment files. |
| /l | Specifies the locale. The default locale is US English. |
| /s | Specifies the volume letter of the system partition. The default is the system partition identified by the firmware. |

## Examples

For information about where to find BCDboot and examples of how to use this command, see the [BCDboot Command-Line Options](/en-us/previous-versions/windows/it-pro/windows-8.1-and-8/hh824874%28v=win.10%29) topic.

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)