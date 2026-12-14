---
title: ftp prompt | Microsoft Learn
description: Reference article for the ftp prompt command, which toggles Prompt mode on and off.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp-prompt_1
platformId: a73a7a01-6713-24e5-8bcc-bf53e7b3f317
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
document_id: fd67e6bb-356a-8520-5802-62b892ff4e93
document_version_independent_id: 94de1b51-16c2-52a5-1c3d-bef206856550
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/ftp-prompt_1.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/ftp-prompt_1
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/ftp-prompt_1.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/ftp-prompt_1.md
---

# ftp prompt

Toggles Prompt mode on and off. By default, Prompt mode is turned on. If Prompt mode is turned on, the ftp command prompts during multiple file transfers to allow you to selectively retrieve or store files.

Note

You can use the [ftp mget](ftp-mget) and [ftp mput](ftp-mput_1) commands to transfer all files when Prompt mode is turned off.

## Syntax

```
prompt
```

### Examples

To toggle Prompt mode on and off, type:

```
prompt
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [Additional FTP guidance](/en-us/previous-versions/orphan-topics/ws.10/cc756013%28v=ws.10%29)