---
title: list providers | Microsoft Learn
description: Reference article for the list providers command, which lists shadow copy providers that are currently registered on the system.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/list-providers
platformId: bfac9b5d-6e2e-3de5-91ca-e622411175ac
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
document_id: d9fdcdd3-5eb1-870d-32c6-c45c2e94f687
document_version_independent_id: 868ab382-b063-66b3-6f4a-b7727f0d0158
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/list-providers.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/list-providers
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/list-providers.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/list-providers.md
---

# list providers

Lists shadow copy providers that are currently registered on the system.

## Syntax

```
list providers
```

### Examples

To list the currently registered shadow copy providers, type:

```
list providers
```

Output that is similar to the following displays:

```
* ProviderID: {b5946137-7b9f-4925-af80-51abd60b20d5}
        Type: [1] VSS_PROV_SYSTEM
        Name: Microsoft Software Shadow Copy provider 1.0
        Version: 1.0.0.7
        CLSID: {65ee1dba-8ff4-4a58-ac1c-3470ee2f376a}
1 provider registered.
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)