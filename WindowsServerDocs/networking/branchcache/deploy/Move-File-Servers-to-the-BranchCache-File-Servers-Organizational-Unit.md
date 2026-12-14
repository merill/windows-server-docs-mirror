---
title: Move File Servers to the BranchCache File Servers Organizational Unit | Microsoft Learn
description: Learn how to add BranchCache file servers to an organizational unit (OU) in Active Directory Domain Services (AD DS).
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/branchcache/deploy/move-file-servers-to-the-branchcache-file-servers-organizational-unit
platformId: 0058568f-7e0e-8d9f-64ac-e31c18a19638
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
author: robinharwood
ms.author: roharwoo
ms.date: 2021-01-05T00:00:00Z
document_id: 811097b5-35cf-a6b5-f1ba-7fad8fbc3f05
document_version_independent_id: c11823c3-8682-adc0-47ef-4faa7b37464b
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/branchcache/deploy/Move-File-Servers-to-the-BranchCache-File-Servers-Organizational-Unit.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/branchcache/deploy/move-file-servers-to-the-branchcache-file-servers-organizational-unit
moniker_range_name: ''
source_path: WindowsServerDocs/networking/branchcache/deploy/Move-File-Servers-to-the-BranchCache-File-Servers-Organizational-Unit.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/branchcache/deploy/Move-File-Servers-to-the-BranchCache-File-Servers-Organizational-Unit.md
---

# Move File Servers to the BranchCache File Servers Organizational Unit

You can use this procedure to add BranchCache file servers to an organizational unit (OU) in Active Directory Domain Services (AD DS).

Membership in **Domain Admins**, or equivalent is the minimum required to perform this procedure.

Note

You must create a BranchCache file servers OU in the Active Directory Users and Computers console before you add computer accounts to the OU with this procedure. For more information, see [Create the BranchCache File Servers Organizational Unit](create-the-branchcache-file-servers-organizational-unit).

### To move file servers to the BranchCache file servers organizational unit

1. On a computer where AD DS is installed, in Server Manager, click **Tools**, and then click **Active Directory Users and Computers**. The Active Directory Users and Computers console opens.
2. In the Active Directory Users and Computers console, locate the computer account for a BranchCache file server, left-click to select the account, and then drag and drop the computer account on the BranchCache file servers OU that you previously created. For example, if you previously created an OU named **BranchCache file servers**, drag and drop the computer account on the **BranchCache file servers** OU.
3. Repeat the previous step for each BranchCache file server in the domain that you want to move to the OU.