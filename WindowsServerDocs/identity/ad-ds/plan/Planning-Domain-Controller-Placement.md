---
title: Planning Domain Controller Placement | Microsoft Learn
description: 'Learn more about: Planning Domain Controller Placement'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/planning-domain-controller-placement
platformId: 8789f006-c9d5-2d39-b543-37eaa8ae0b8f
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: ad-ds
ms.update-cycle: 1095-days
author: robinharwood
ms.author: roharwoo
ms.date: 2025-05-12T00:00:00Z
ms.topic: concept-article
document_id: 4f5782e1-2456-caed-e9ac-7bfb1e56e964
document_version_independent_id: 0580972d-8cf5-3b55-a247-080d2cbe9a85
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-ds/plan/Planning-Domain-Controller-Placement.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-ds/plan/planning-domain-controller-placement
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-ds/plan/Planning-Domain-Controller-Placement.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-ds/plan/Planning-Domain-Controller-Placement.md
---

# Planning Domain Controller Placement

After you have gathered all of the network information that will be used to design your site topology, plan where you want to place domain controllers, including forest root domain controllers, regional domain controllers, operations master role holders, and global catalog servers.

In Windows Server 2008 , you can also take advantage of read-only domain controllers (RODCs). An RODC is a new type of domain controller that hosts read-only partitions of the Active Directory database. Except for account passwords, an RODC holds all the Active Directory objects and attributes that a writable domain controller holds. However, changes can't be made to the database that is stored on the RODC. Changes must be made on a writable domain controller and then replicated back to the RODC.

An RODC is designed primarily to be deployed in remote or branch office environments, which typically have relatively few users, poor physical security, relatively poor network bandwidth to a hub site, and personnel with limited knowledge of information technology (IT). Deploying RODCs results in improved security and more efficient access to network resources. For more information about RODC features, see [AD DS: Read-Only Domain Controllers](/en-us/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/cc732801%28v=ws.10%29). For information about how to deploy an RODC, see the [Read-Only Domain Controllers Step-by-Step Guide](/en-us/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/cc772234%28v=ws.10%29)

Note

This guide does not explain how you determine the proper number of domain controllers and the domain controller hardware requirements for each domain that is represented in each site.