---
title: Designing the Logical Structure | Microsoft Learn
description: 'Learn more about: Designing the Logical Structure'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/designing-the-logical-structure
platformId: b5a5073d-fe43-6609-f5c0-f6f71032dfbd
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
document_id: b2e9d655-d7f8-64d2-0969-4f0f241fd223
document_version_independent_id: 9a5bf83f-5d07-f952-6a96-042e512e2d7f
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-ds/plan/Designing-the-Logical-Structure.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-ds/plan/designing-the-logical-structure
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-ds/plan/Designing-the-Logical-Structure.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-ds/plan/Designing-the-Logical-Structure.md
---

# Designing the Logical Structure

Active Directory Domain Services (AD DS) enables organizations to create a scalable, secure, and manageable infrastructure for user and resource management. It also enables them to support directory-enabled applications.

A well-designed Active Directory logical structure provides the following benefits:

- Simplified management of Microsoft Windows-based networks that contain large numbers of objects
- A consolidated domain structure and reduced administration costs
- The ability to delegate administrative control over resources, as appropriate
- Reduced impact on network bandwidth
- Simplified resource sharing
- Optimal search performance
- Low total cost of ownership

A well-designed Active Directory logical structure facilitates the efficient integration of such features as Group Policy; desktop lockdown; software distribution; and user, group, workstation, and server administration into your system. In addition, a carefully designed logical structure facilitates the integration of Microsoft and non-Microsoft applications and services, such as Microsoft Exchange Server, public key infrastructure (PKI), and a domain-based distributed file system (DFS).

When you design an Active Directory logical structure before you deploy AD DS, you can optimize your deployment process to best take advantage of Active Directory features. To design the Active Directory logical structure, your design team first identifies the requirements for your organization and, based on this information, decides where to place the forest and domain boundaries. Then, the design team decides how to configure the Domain Name System (DNS) environment to meet the needs of the forest. Finally, the design team identifies the organizational unit (OU) structure that is required to delegate the management of resources in your organization.

## In this guide

- [Understanding the Active Directory Logical Model](understanding-the-active-directory-logical-model)
- [Identifying the Deployment Project Participants](identifying-the-deployment-project-participants)
- [Creating a Forest Design](creating-a-forest-design)
- [Creating a Domain Design](creating-a-domain-design)
- [Creating a DNS Infrastructure Design](creating-a-dns-infrastructure-design)
- [Creating an Organizational Unit Design](creating-an-organizational-unit-design)
- [Appendix A: DNS Inventory](appendix-a--dns-inventory)