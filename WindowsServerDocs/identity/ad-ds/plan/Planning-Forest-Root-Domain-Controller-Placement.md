---
title: Planning Forest Root Domain Controller Placement | Microsoft Learn
description: 'Learn more about: Planning Forest Root Domain Controller Placement'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/planning-forest-root-domain-controller-placement
platformId: 48c9bb84-1b15-69c4-87b6-ede18385c426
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
document_id: 3798bba8-e2cc-26eb-ad87-16b8792c6e97
document_version_independent_id: 61497765-53d9-8e9a-8f97-7eeacb1874ab
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-ds/plan/Planning-Forest-Root-Domain-Controller-Placement.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-ds/plan/planning-forest-root-domain-controller-placement
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-ds/plan/Planning-Forest-Root-Domain-Controller-Placement.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-ds/plan/Planning-Forest-Root-Domain-Controller-Placement.md
---

# Planning Forest Root Domain Controller Placement

Forest root domain controllers are needed to create trust paths for clients that need to access resources in domains other than their own. Place forest root domain controllers in hub locations and at locations that host datacenters. If users in a given location need to access resources from other domains in the same location, and the network availability between the datacenter and the user location is unreliable, you can either add a forest root domain controller in the location or create a shortcut trust between the two domains. It is more cost efficient to create a shortcut trust between the domains unless you have other reasons to place a forest root domain controller in that location.

Shortcut trusts help to optimize authentication requests made from users located in either domain. For more information about shortcut trusts between domains, see the article [Understanding When to Create a Shortcut Trust](/en-us/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/cc754538%28v=ws.11%29).

For a worksheet to assist you in documenting your forest root domain controller placement, see [Job Aids for Windows Server 2003 Deployment Kit](https://microsoft.com/download/details.aspx?id=9608), download Job\_Aids\_Designing\_and\_Deploying\_Directory\_and\_Security\_Services.zip, and open "Domain Controller Placement" (DSSTOPO\_4.doc).

You will need to refer to this information when you create the forest root domain. For more information about deploying the forest root domain, see [Deploying a Windows Server 2008 Forest Root Domain](/en-us/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/cc731174%28v=ws.10%29).