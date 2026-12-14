---
title: dfsdiag testdcs | Microsoft Learn
description: Reference article for the dfsdiag testdcs command, which checks the configuration of domain controllers in the specified domain.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dfsdiag-testdcs
platformId: 42d6eb59-0c87-ecfc-55a8-a439f90809f8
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
document_id: f6488fa4-b2da-d836-4feb-28034a3da08d
document_version_independent_id: bdf2891c-a413-3f53-3d06-3c646d00c40a
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/dfsdiag-testdcs.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/dfsdiag-testdcs
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/dfsdiag-testdcs.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/dfsdiag-testdcs.md
---

# dfsdiag testdcs

Checks the configuration of domain controllers by performing the following tests on each domain controller in the specified domain:

- Verifies that the Distributed File System (DFS) Namespace service is running and that its startup type is set to **Automatic**.
- Checks for the support of site-costed referrals for NETLOGON and SYSvol.
- Verifies the consistency of the site association by hostname and IP address.

## Syntax

```
dfsdiag /testdcs [/domain:<domain_name>]
```

### Parameters

| Parameter | Description |
| --- | --- |
| /domain:`<domain_name>` | Name of the domain to check. This parameter is optional. The default value is the local domain to which the local host is joined. |

## Examples

To verify the configuration of domain controllers in the *contoso.com* domain, type:

```
dfsdiag /testdcs /domain:contoso.com
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [dfsdiag command](dfsdiag)