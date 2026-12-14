---
title: DirectAccess Known Issues | Microsoft Learn
description: This topic provides a link to Microsoft Technical Support documents for DirectAccess in Windows Server 2016.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/remote/remote-access/directaccess/directaccess-known-issues
platformId: 509c803a-8712-ced6-56c1-1d7734792a3f
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: remote
ms.update-cycle: 1095-days
ms.topic: troubleshooting-known-issue
ms.author: roharwoo
author: robinharwood
ms.date: 2023-06-19T00:00:00Z
document_id: 693ad579-d11f-7353-3b37-6ae8c7f79ac1
document_version_independent_id: cf3ccc86-8382-387b-2d9b-e1a60db37255
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/remote/remote-access/directaccess/DirectAccess-Known-Issues.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: remote/remote-access/directaccess/directaccess-known-issues
moniker_range_name: ''
source_path: WindowsServerDocs/remote/remote-access/directaccess/DirectAccess-Known-Issues.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/remote/remote-access/directaccess/DirectAccess-Known-Issues.md
---

# DirectAccess Known Issues

## DNS registration of DirectAccess client IPv6 addresses

Starting with the Windows 10 May 2020 Update, a client no longer registers its IP addresses on DNS servers configured in a Name Resolution Policy Table (NRPT). If DNS registration is needed, for example **Manage Out**, it can be explicitly enabled with this registry key on the client:

Path: `HKLM\System\CurrentControlSet\Services\Dnscache\Parameters` Type: `DWORD` Value name: `DisableNRPTForAdapterRegistration` Values:`1` - DNS Registration disabled (default since the Windows 10 May 2020 Update)`0` - DNS Registration enabled