---
title: Install the AD FS Role Service | Microsoft Learn
description: 'Learn more about: Install the AD FS Role Service'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/deployment/install-the-ad-fs-role-service
platformId: 07975752-043c-dd70-10e8-6367222b4854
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
ms.topic: install-set-up-deploy
document_id: a6363849-a4ec-cb51-a943-a9dcb49657e0
document_version_independent_id: 378105e4-a7d3-5e52-5815-18035b849383
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/deployment/Install-the-AD-FS-Role-Service.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/deployment/install-the-ad-fs-role-service
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/deployment/Install-the-AD-FS-Role-Service.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/deployment/Install-the-AD-FS-Role-Service.md
---

# Install the AD FS Role Service

You can use the following procedure to install the AD FS role service on a computer that is running Windows Server 2012 R2 to become the first federation server in a federation server farm or a federation server in an existing federation server farm.

Membership in **Administrators**, or equivalent, on the local computer is the minimum requirement to complete this procedure. Review details about using the appropriate accounts and group memberships at [Local and Domain Default Groups](/en-us/previous-versions/orphan-topics/ws.10/dd728026%28v=ws.10%29).

### To install the AD FS server role via the Add roles and features wizard

1. Open Server Manager. To open Server Manager, click **Server Manager** on the **Start** screen, or **Server Manager** in the taskbar on the desktop. In the **Quick Start** tab of the **Welcome** tile on the **Dashboard** page, click **Add roles and features**. Alternatively, you can click **Add Roles and Features** on the **Manage** menu.
2. On the **Before you begin** page, click **Next**.
3. On the **Select installation type** page, click **Role-based or Feature-based installation**, and then click **Next**.
4. On the **Select destination server** page, click **Select a server from the server pool**, verify that the target computer is selected, and then click **Next**.
5. On the **Select server roles** page, click **Active Directory Federation Services**, and then click **Next**.
6. On the **Select features** page, click **Next**. The required prerequisites are preselected for you. You do not have to select any other features.
7. On the **Active Directory Federation Service (AD FS)** page, click **Next**.
8. After you verify the information on the **Confirm installation selections** page, click **Install**.
9. On the **Installation progress** page, verify that everything installed correctly, and then click **Close**.

### To install the AD FS server role via Windows PowerShell

1. On the computer that you want to configure as a federation server, open the Windows PowerShell command window, and then run the following command: `Install-windowsfeature adfs-federation -IncludeManagementTools`.