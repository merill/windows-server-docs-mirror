---
title: nslookup set class | Microsoft Learn
description: Reference article for the nslookup set class command, which changes the query class.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup-set-class
platformId: 405db201-1e98-d486-f611-ae9bd8206bfd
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
document_id: 2808d0cb-b9b7-3250-8669-bfbf7ab08363
document_version_independent_id: 089ce72c-1340-6cfb-cd34-4f35325edbea
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/nslookup-set-class.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/nslookup-set-class
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/nslookup-set-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/nslookup-set-class.md
---

# nslookup set class

Changes the query class. The class specifies the protocol group of the information.

## Syntax

```
set class=<class>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<class>` | The valid values include:<br>- **IN:** Specifies the Internet class. This is the default value.<br>- **CHAOS:** Specifies the Chaos class.<br>- **HESIOD:** Specifies the MIT Athena Hesiod class.<br>- **ANY:** Specifies to use any of the previously listed values. |
| /? | Displays help at the command prompt. |
| /help | Displays help at the command prompt. |

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)