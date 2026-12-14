---
title: subst | Microsoft Learn
description: Reference article for the subst command, which associates a path with a drive letter.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/subst
platformId: 64ad1810-6465-d858-69a5-7706633153e9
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
document_id: edd1faab-d61a-c715-9a3e-c559cbeeda36
document_version_independent_id: 49e5af1d-5d8e-20d2-ec8e-49694c1255e3
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/subst.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/subst
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/subst.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/subst.md
---

# subst

Associates a path with a drive letter. If used without parameters, **subst** displays the names of the virtual drives in effect.

## Syntax

```
subst [<drive1>: [<drive2>:]<path>]
subst <drive1>: /d
```

### Parameters

| Parameter | Description |
| --- | --- |
| `<drive1>:` | Specifies the virtual drive to which you want to assign a path. |
| `[<drive2>:]<path>` | Specifies the physical drive and path that you want to assign to a virtual drive. |
| /d | Deletes a substituted (virtual) drive. |
| /? | Displays help at the command prompt. |

## Remarks

- The following commands don't work and must not be used on drives specified in the **subst** command:

    - [chkdsk command](chkdsk)

        [diskcomp command](diskcomp)

        [diskcopy command](diskcopy)

        [format command](format)

        [label command](label)

        [recover command](recover)
- The `<drive1>` parameter must be within the range that is specified by the **lastdrive** command. If not, **subst** displays the following error message: `Invalid parameter - drive1:`

## Examples

To create a virtual drive z for the path b:\user\betty\forms, type:

```
subst z: b:\user\betty\forms
```

Instead of typing the full path, you can reach this directory by typing the letter of the virtual drive followed by a colon as follows:

```
z:
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)