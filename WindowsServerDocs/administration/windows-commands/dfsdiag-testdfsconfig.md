---
title: dfsdiag testdfsconfig | Microsoft Learn
description: Reference article for the dfsdiag testdfsconfig, which checks the configuration of a Distributed File System (DFS) namespace.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dfsdiag-testdfsconfig
platformId: 33cbef3b-a9eb-593e-561e-7f1bdb16a849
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
ms.date: 2022-06-30T00:00:00Z
document_id: 9836d358-6cf3-5bc7-36e8-2950e6979258
document_version_independent_id: 8396c0bb-24b1-e075-8c02-cfe8e89ca54c
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/dfsdiag-testdfsconfig.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/dfsdiag-testdfsconfig
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/dfsdiag-testdfsconfig.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/dfsdiag-testdfsconfig.md
---

# dfsdiag testdfsconfig

Checks the configuration of a Distributed File System (DFS) namespace by performing the following actions:

- Verifies that the DFS Namespace service is running and that its startup type is set to **Automatic** on all namespace servers.
- Verifies that the DFS registry configuration is consistent among namespace servers.
- Validates the following dependencies on clustered namespace servers:

    - Namespace root resource dependency on network name resource.
    - Network name resource dependency on IP address resource.
    - Namespace root resource dependency on physical disk resource.

## Syntax

```
dfsdiag /testdfsconfig /DFSroot:<namespace>
```

#### Parameters

| Parameter | Description |
| --- | --- |
| /DFSroot:`<namespace>` | The namespace (DFS root) to diagnose. |

## Examples

To verify the configuration of Distributed File System (DFS) namespaces in *contoso.com\MyNamespace*, type:

```
dfsdiag /testdfsconfig /DFSroot:\\contoso.com\MyNamespace
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [dfsdiag command](dfsdiag)