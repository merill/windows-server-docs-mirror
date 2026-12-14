---
title: Deploy a Software Defined Network Infrastructure | Microsoft Learn
description: This topic provides links to topics on how to deploy a Microsoft Software Defined Network (SDN) infrastructure using scripts in Windows Server 2019 and 2016.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/sdn/deploy/deploy-a-software-defined-network-infrastructure
platformId: 15cd1632-d7da-cd33-43a0-73999bb7519b
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: sdn
ms.update-cycle: 1095-days
ms.topic: how-to
ms.date: 2021-10-28T00:00:00Z
ms.author: roharwoo
author: robinharwood
document_id: 407ad9e1-1178-d454-7aa4-749bd2e1d48f
document_version_independent_id: c6a6b7a5-bc24-8fff-9a7c-8d9bd7259398
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/sdn/deploy/Deploy-a-Software-Defined-Network-Infrastructure.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/sdn/deploy/deploy-a-software-defined-network-infrastructure
moniker_range_name: ''
source_path: WindowsServerDocs/networking/sdn/deploy/Deploy-a-Software-Defined-Network-Infrastructure.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/sdn/deploy/Deploy-a-Software-Defined-Network-Infrastructure.md
---

# Deploy a Software Defined Network Infrastructure

Deploy Microsoft's Software Defined Networking (SDN) infrastructure.

These deployments include all the technologies you need for a fully functional infrastructure, including Hyper-V Network Virtualization (HNV), network controllers, software load balancers (SLB/MUX), and gateways.

## Set up SDN infrastructure in the VMM fabric

- [Set up a Software Defined Network (SDN) infrastructure in the VMM fabric](/en-us/system-center/vmm/deploy-sdn)

    Use this method if you want to incorporate System Center Virtual Machine Manger (VMM) to manage your SDN infrastructure.

## Deploy SDN infrastructure using scripts

- [Deploy a Software Defined Network infrastructure using scripts](deploy-a-software-defined-network-infrastructure-using-scripts)

    Use this method if you do not want to use VMM to manage your SDN infrastructure, or if you have another management method.

## Deploy individual SDN technologies instead of an entire infrastructure

If you want to deploy individual SDN technologies instead of an entire infrastructure, see: [Deploy Software Defined Network Technologies using Windows PowerShell](deploy-software-defined-network-technologies-using-windows-powershell).