---
title: Enable Hash Publication for Domain Member File Servers | Microsoft Learn
description: Learn how to enable BranchCache hash publication for multiple file servers.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/branchcache/deploy/enable-hash-publication-for-domain-member-file-servers
platformId: 04035bb0-8cca-53c8-63d2-2a85f6ccf038
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: networking
ms.update-cycle: 1095-days
ms.topic: how-to
ms.author: roharwoo
author: robinharwood
ms.date: 2021-01-05T00:00:00Z
document_id: c73d25d6-e575-e9e5-28ff-9ed2d7365f5f
document_version_independent_id: 61b23783-03b1-cc3d-effe-2e92e959ba97
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/branchcache/deploy/Enable-Hash-Publication-for-Domain-Member-File-Servers.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/branchcache/deploy/enable-hash-publication-for-domain-member-file-servers
moniker_range_name: ''
source_path: WindowsServerDocs/networking/branchcache/deploy/Enable-Hash-Publication-for-Domain-Member-File-Servers.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/branchcache/deploy/Enable-Hash-Publication-for-Domain-Member-File-Servers.md
---

# Enable Hash Publication for Domain Member File Servers

When you're using Active Directory Domain Services (AD DS), you can use domain Group Policy to enable BranchCache hash publication for multiple file servers. To do so, you must create an organizational unit (OU), add file servers to the OU, create a BranchCache hash publication Group Policy Object (GPO), and then configure the GPO.

See the following topics to enable hash publication for multiple file servers.

- [Create the BranchCache File Servers Organizational Unit](create-the-branchcache-file-servers-organizational-unit)
- [Move File Servers to the BranchCache File Servers Organizational Unit](move-file-servers-to-the-branchcache-file-servers-organizational-unit)
- [Create the BranchCache Hash Publication Group Policy Object](create-the-branchcache-hash-publication-group-policy-object)
- [Configure the BranchCache Hash Publication Group Policy Object](configure-the-branchcache-hash-publication-group-policy-object)