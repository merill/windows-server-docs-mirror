---
title: Create a User Role for Access Control | Microsoft Learn
description: Learn how to create a new Access Control user role in the IPAM client console.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/technologies/ipam/create-a-user-role-for-access-control
platformId: e5868638-bded-6136-4127-e8d3e692e688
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
ms.date: 2020-08-07T00:00:00Z
document_id: f5c54bf2-2ff6-acd0-1953-a59def2ce340
document_version_independent_id: d7f4ef9f-982a-4d15-97eb-9a3b2c584885
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/technologies/ipam/Create-a-User-Role-for-Access-Control.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/technologies/ipam/create-a-user-role-for-access-control
moniker_range_name: ''
source_path: WindowsServerDocs/networking/technologies/ipam/Create-a-User-Role-for-Access-Control.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/technologies/ipam/Create-a-User-Role-for-Access-Control.md
---

# Create a User Role for Access Control

You can use this topic to create a new Access Control user role in the IPAM client console.

Membership in **Administrators**, or equivalent, is the minimum required to perform this procedure.

Note

After you create a role, you can create an access policy to assign the role to a specific user or Active Directory group. For more information, see [Create an Access Policy](create-an-access-policy).

### To create a role

1. In Server Manager, click **IPAM**. The IPAM client console appears.
2. In the navigation pane, click **ACCESS CONTROL**, and in the lower navigation pane, click **Roles**.

    ![Access control roles](../../media/create-a-user-role-for-access-control/ipam_createuserrole_01.jpg)
3. Right-click **Roles**, and then click **Add User Role**.

    ![Add User Role](../../media/create-a-user-role-for-access-control/ipam_createuserrole_02.jpg)
4. The **Add or Edit Role** dialog box opens. In **Name**, type a name for the role that makes the role function clear. For example, if you want to create a role that allows Administrators to manage DNS SRV resource records, you might name the role **IPAMSrv**. If needed, scroll down in **Operations** to locate the type of operations you want to define for the role. For this example, scroll down to **DNS resource record management operations**.

    ![DNS resource record management operations](../../media/create-a-user-role-for-access-control/ipam_createuserrole_03.jpg)
5. Expand **DNS resource record management operations**, and then locate **SRV record operations**.

    ![SRV record operations](../../media/create-a-user-role-for-access-control/ipam_createuserrole_04.jpg)
6. Expand and select **SRV record operations**, and then click **OK**.

    ![Select SRV record operations](../../media/create-a-user-role-for-access-control/ipam_createuserrole_05.jpg)
7. In the IPAM client console, click the role that you just created. In **Details View,** the permitted operations for the role are displayed.

    ![New role details](../../media/create-a-user-role-for-access-control/ipam_createuserrole_06.jpg)