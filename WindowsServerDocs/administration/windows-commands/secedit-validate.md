---
title: secedit validate | Microsoft Learn
description: Reference article for the secedit validate command, which validates the security settings stored in a security template.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/secedit-validate
platformId: 36dad2ad-03d6-72f6-e7cd-025e267cd085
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
document_id: e9f353a9-7085-7e80-19d7-8a5b1e25a481
document_version_independent_id: 2dbf0016-1ccb-d089-32fc-274b676cf45b
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/secedit-validate.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/secedit-validate
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/secedit-validate.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/secedit-validate.md
---

# secedit validate

Validates the security settings stored in a security template (.inf file). Validating security templates can help you determine if one is corrupted or inappropriately set. Corrupted or inappropriately set security templates aren't applied.

## Syntax

```
secedit /validate <configuration file name>
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<configuration file name>` | Required. Specifies the path and file name for the security template that will be validated. Log files aren't updated by this command. |

## Examples

To verify that the rollback .inf file, *secRBKcontoso.inf*, is still valid after rollback, type:

```
secedit /validate secRBKcontoso.inf
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [secedit /analyze](secedit-analyze)
- [secedit /configure](secedit-configure)
- [secedit /export](secedit-export)
- [secedit /generaterollback](secedit-generaterollback)
- [secedit /import](secedit-import)