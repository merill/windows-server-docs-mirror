---
title: Determine Your Federated Application Strategy in the Resource Partner | Microsoft Learn
description: 'Learn more about: Determine Your Federated Application Strategy in the Resource Partner'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/design/determine-your-federated-application-strategy-in-the-resource-partner
platformId: 6b77f062-8bf8-c2d3-15eb-d146d2f98908
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: ad-fs
ms.update-cycle: 1095-days
ms.author: justinha
author: Justinha
ms.date: 2025-04-08T00:00:00Z
ms.topic: concept-article
document_id: 019a5dd2-0f8d-c444-0f0a-58cf3a74a54e
document_version_independent_id: bcf32891-8893-ff5c-4e0a-9164a6e1a89d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/design/Determine-Your-Federated-Application-Strategy-in-the-Resource-Partner.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/design/determine-your-federated-application-strategy-in-the-resource-partner
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/design/Determine-Your-Federated-Application-Strategy-in-the-Resource-Partner.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/design/Determine-Your-Federated-Application-Strategy-in-the-Resource-Partner.md
---

# Determine Your Federated Application Strategy in the Resource Partner

An important part of designing a new Active Directory Federation Services (AD FS) infrastructure in the resource partner organization is determining your full set of applications and services that will be used to participate in the federation and which account partners will be the recipients of those resources. Before you design a federated application and services strategy, consider the following questions:

- Will you be enabling and deploying an ASP.NET application or a Windows Communication Foundation (WCF) service for federation?
- Will users on your corporate network require access to the federated application or service through Windows Integrated Authentication?
- Will the federated application or service be used by users in your perimeter network? If so, will Windows Integrated Authentication be required?
- Are all of the Web servers that host federated applications running a Windows Server operating system and Internet Information Services (IIS)?
- Who will the federated application or service provide resources for?

Answering these questions will help you plan a solid AD FS design. It will also assist you in creating a federated application and services strategy that is cost effective and resource efficient. For more information about designing the most appropriate federated application and services strategy for your organization, see the following topics in this guide:

- [Provide Your Active Directory Users Access to Your Claims-Aware Applications and Services](provide-your-active-directory-users-access-to-your-claims-aware-applications-and-services)
- [Provide Your Active Directory Users Access to the Applications and Services of Other Organizations](provide-your-active-directory-users-access-to-the-applications-and-services-of-other-organizations)
- [Provide Users in Another Organization Access to Your Claims-Aware Applications and Services](provide-users-in-another-organization-access-to-your-claims-aware-applications-and-services)

For more information about how to create a claims-aware ASP.NET application or WCF service, see [Windows Identity Foundation SDK](/en-us/previous-versions/troubleshoot/dotnet/framework/windows-identity-foundation).