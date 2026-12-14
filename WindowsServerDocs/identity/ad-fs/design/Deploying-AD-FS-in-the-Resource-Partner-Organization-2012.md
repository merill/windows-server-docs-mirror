---
title: Deploying AD FS in the Resource Partner Organization | Microsoft Learn
description: 'Learn more about: Deploying AD FS in the Resource Partner Organization'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/design/deploying-ad-fs-in-the-resource-partner-organization-2012
platformId: a43ebfe0-e9a7-513b-c2a7-eea401215b68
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
ms.date: 2024-02-13T00:00:00Z
ms.topic: concept-article
document_id: a0abfbd1-bc95-db0d-0e6c-ffe1acc6829c
document_version_independent_id: 7539dd1b-7f6c-2ac9-30da-a999d835c4bc
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/design/Deploying-AD-FS-in-the-Resource-Partner-Organization-2012.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/design/deploying-ad-fs-in-the-resource-partner-organization-2012
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/design/Deploying-AD-FS-in-the-Resource-Partner-Organization-2012.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/design/Deploying-AD-FS-in-the-Resource-Partner-Organization-2012.md
---

# Deploying AD FS in the Resource Partner Organization

The resource partner organization in Active Directory Federation Services (AD FS) represents the organization whose Web servers may be protected by a resource-side federation server. The federation server at the resource partner uses the security tokens that are produced by the account partner to provide claims to the Web servers that are located in the resource partner.

In scenarios in which you need to provide access to federated services or applications to many different users—when some users reside in different organizations—you can configure the resource federation server so that you can deploy multiple account partners.

For more information about how to set up and configure a resource partner organization, see [Checklist: Configuring the Resource Partner Organization](../deployment/checklist--configuring-the-resource-partner-organization).