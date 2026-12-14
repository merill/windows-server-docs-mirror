---
title: Create the BranchCache File Servers Organizational Unit | Microsoft Learn
description: Learn how to create an organizational unit (OU) in Active Directory Domain Services (AD DS) for BranchCache file servers.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/branchcache/deploy/create-the-branchcache-file-servers-organizational-unit
platformId: f57e2b7b-faf8-24af-5ebe-13256923ca3d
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
document_id: 12766a52-8611-8d08-60a8-5dd73e9b945f
document_version_independent_id: d68d0201-5fc3-eef6-7683-6288c1a0f9de
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/branchcache/deploy/Create-the-BranchCache-File-Servers-Organizational-Unit.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/branchcache/deploy/create-the-branchcache-file-servers-organizational-unit
moniker_range_name: ''
source_path: WindowsServerDocs/networking/branchcache/deploy/Create-the-BranchCache-File-Servers-Organizational-Unit.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/branchcache/deploy/Create-the-BranchCache-File-Servers-Organizational-Unit.md
---

# Create the BranchCache File Servers Organizational Unit

You can use this procedure to create an organizational unit (OU) in Active Directory Domain Services (AD DS) for BranchCache file servers.

Membership in **Domain Admins**, or equivalent is the minimum required to perform this procedure.

### To create the BranchCache file servers organizational unit

1. On a computer where AD DS is installed, in Server Manager, click **Tools**, and then click **Active Directory Users and Computers**. The Active Directory Users and Computers console opens.
2. In the Active Directory Users and Computers console, right-click the domain to which you want to add an OU. For example, if your domain is named example.com, right click **example.com**. Point to **New**, and then click **Organizational Unit**. The **New Object - Organizational Unit** dialog box opens.
3. In the **New Object - Organizational Unit** dialog box, in **Name**, type a name for the new OU. For example, if you want to name the OU BranchCache file servers, type **BranchCache file servers**, and then click **OK**.