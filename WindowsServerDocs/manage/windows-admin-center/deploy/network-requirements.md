---
title: Windows Admin Center Network Requirements | Microsoft Learn
description: Networking requirements to use Windows Admin Center.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/deploy/network-requirements
platformId: b28597c2-35ff-a66b-839e-2e5a567b3996
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: windows-admin-center
ms.update-cycle: 365-days
feedback_product_url: https://aka.ms/wacfeedback
ms.topic: concept-article
author: robinharwood
ms.author: roharwoo
ms.date: 2023-01-12T00:00:00Z
document_id: d81cd846-91e6-dc59-57cc-c0a25ffe9a92
document_version_independent_id: d81cd846-91e6-dc59-57cc-c0a25ffe9a92
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/manage/windows-admin-center/deploy/network-requirements.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: manage/windows-admin-center/deploy/network-requirements
moniker_range_name: ''
source_path: WindowsServerDocs/manage/windows-admin-center/deploy/network-requirements.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/manage/windows-admin-center/deploy/network-requirements.md
---

# Windows Admin Center Network Requirements

This article describes the networking requirements for using Windows Admin Center to manage your servers and clusters.

## Networking configuration

Windows Admin Center communicates outbound securely to endpoints over TCP port 443. By default, the Windows Admin Center gateway and browser use the default route to the internet to perform actions. You can optionally configure the gateway to use a proxy server if your network requires it.

You need to open endpoints on two sources:

- **Gateway**: This server or client machine is where you install the Windows Admin Center gateway (.exe).
- **Browser**: This machine is where you access the Windows Admin Center web service.

If your firewall or proxy server restricts outbound connectivity, make sure that it doesn't block the URLs listed in the following section.

## Gateway URLs

| URL | Description | When required |
| --- | --- | --- |
| `aka.ms` | Acquire and maintain Windows Admin Center | Always. |
| `download.microsoft.com` | Acquire and maintain Windows Admin Center | Always. |
| `pkgs.dev.azure.com` | Extension management | Always. |
| `*.vsblob.visualstudio.com` | Extension management | Always. |
| `login.microsoftonline.com` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure public cloud. |
| `graph.microsoft.com` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure public cloud. |
| `graph.windows.net` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure public cloud. |
| `management.azure.com` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure public cloud. |
| `login.microsoftonline.us` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure US Government cloud. |
| `management.usgovcloudapi.net` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure US Government cloud. |
| `graph.windows.net` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure US Government cloud. |
| `management.core.usgovcloudapi.net` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure US Government cloud. |
| `login.partner.microsoftonline.cn` | Azure endpoints for communication | When you use Azure Hybrid Services in Azure operated by 21Vianet. |
| `management.chinacloudapi.cn` | Azure endpoints for communication | When you use Azure Hybrid Services in Azure operated by 21Vianet. |
| `graph.chinacloudapi.cn` | Azure endpoints for communication | When you use Azure Hybrid Services in Azure operated by 21Vianet. |
| `management.core.chinacloudapi.cn` | Azure endpoints for communication | When you use Azure Hybrid Services in Azure operated by 21Vianet. |

### Browser URLs

| URL | Description | When required |
| --- | --- | --- |
| `winadmincenterassets.blob.core.windows.net` | Extension management | Always. |
| `js.monitor.azure.com` | Extension management | Always. |
| `nuget.org` | Extension management | Always. |
| `announcements.blob.core.windows.net` | Extension management | Always. |
| `browser.events.data.microsoft.com` | Acquire and maintain Windows Admin Center | Optionally. |
| `login.microsoftonline.com` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure public cloud. |
| `graph.microsoft.com` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure public cloud. |
| `graph.windows.net` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure public cloud. |
| `portal.azure.com` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure public cloud. |
| `login.microsoftonline.us` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure US Government cloud. |
| `management.usgovcloudapi.net` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure US Government cloud. |
| `graph.windows.net` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure US Government cloud. |
| `portal.azure.us` | Azure endpoints for communication | When you use Azure Hybrid Services in the Azure US Government cloud. |
| `login.partner.microsoftonline.cn` | Azure endpoints for communication | When you use Azure Hybrid Services in Azure operated by 21Vianet. |
| `management.chinacloudapi.cn` | Azure endpoints for communication | When you use Azure Hybrid Services in Azure operated by 21Vianet. |
| `graph.chinacloudapi.cn` | Azure endpoints for communication | When you use Azure Hybrid Services in Azure operated by 21Vianet. |
| `portal.azure.cn` | Azure endpoints for communication | When you use Azure Hybrid Services in Azure operated by 21Vianet. |