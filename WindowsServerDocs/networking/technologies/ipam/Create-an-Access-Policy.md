---
title: Create an Access Policy | Microsoft Learn
description: Learn how to create an access policy in the IPAM client console.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/technologies/ipam/create-an-access-policy
platformId: 0cf3c3a8-bd3f-ba26-5e05-d554bc1259e2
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
ms.date: 2020-08-07T00:00:00Z
ai-usage: ai-assisted
ms.custom: sfi-image-nochange
document_id: 714ef634-e033-f3a7-7247-f7acdf7d86df
document_version_independent_id: a4dca32b-02bc-3e4f-dd0b-44f3aefe0cb1
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/technologies/ipam/Create-an-Access-Policy.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/technologies/ipam/create-an-access-policy
moniker_range_name: ''
source_path: WindowsServerDocs/networking/technologies/ipam/Create-an-Access-Policy.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/technologies/ipam/Create-an-Access-Policy.md
---

# Create an Access Policy

You can use this topic to create an access policy in the IPAM client console.

Membership in **Administrators**, or equivalent, is the minimum required to perform this procedure.

Note

You can create an access policy for a specific user or for a user group in Active Directory. When you create an access policy, you must select either a built-in IPAM role or a custom role that you have created. For more information on custom roles, see [Create a User Role for Access Control](create-a-user-role-for-access-control).

## To create an access policy

1. In Server Manager, click **IPAM**. The IPAM client console appears.
2. In the navigation pane, click **ACCESS CONTROL**. In the lower navigation pane, right-click **Access Policies**, and then click **Add Access Policy**.

    ![Screenshot of Server Manager showing the Access Policies option highlighted and the Add Access Policy option available for selection.](../../media/create-an-access-policy/ipam_createap_01.jpg)
3. The **Add Access Policy** dialog box opens. In **User Settings**, click **Add**.

    ![Screenshot of the Server Manager Add Access Policy dialog box with the Add button in User Settings and New button in Access Settings.](../../media/create-an-access-policy/ipam_createap_02.jpg)
4. The **Select User or Group** dialog box opens. Click **Locations**.

    ![Screenshot of the Select User or Group dialog box in Server Manager with the Locations button available.](../../media/create-an-access-policy/ipam_createap_03.jpg)
5. The **Locations** dialog box opens. Browse to the location that contains the user account, select the location, and then click **OK**. The **Locations** dialog box closes.

    ![Screenshot of the Locations dialog box in Server Manager with the corp.contoso.com domain selected.](../../media/create-an-access-policy/ipam_createap_04.jpg)
6. In the **Select User or Group** dialog box, in **Enter the object name to select**, type the user account name for which you want to create an access policy. Click **OK**.
7. In **Add Access Policy**, in **User Settings**, **User alias** now contains the user account to which the policy applies. In **Access Settings**, click **New**.

    ![Screenshot of the Add Access Policy dialog box in Server Manager showing a user alias and the New button.](../../media/create-an-access-policy/ipam_createap_05.jpg)
8. In **Add Access Policy**, **Access Settings** changes to **New Setting**.

    ![Screenshot of the Add Access Policy dialog box in Server Manager showing the New Setting area for selecting a role and access scope.](../../media/create-an-access-policy/ipam_createap_06.jpg)
9. Click **Select role** to expand the list of roles. Select one of the built-in roles or, if you have created new roles, select one of the roles that you created. For example, if you created the IPAMSrv role to apply to the user, click **IPAMSrv**.

    ![Screenshot of the Add Access Policy dialog box in Server Manager showing the expanded Select role list with IPAMSrv available.](../../media/create-an-access-policy/ipam_createap_07.jpg)
10. Click **Add Setting**.

    ![Screenshot of the Add Access Policy dialog box in Server Manager showing IPAMSrv selected with the Global access scope and Add Setting button.](../../media/create-an-access-policy/ipam_createap_08.jpg)
11. The role is added to the access policy. To create additional access policies, click **Apply**, and then repeat these steps for each policy that you want to create. If you do not want to create additional policies, click **OK**.

    ![Screenshot of the Add Access Policy dialog box in Server Manager showing the IPAMSrv role with the Global access scope added.](../../media/create-an-access-policy/ipam_createap_09.jpg)
12. In the IPAM client console display pane, verify that the new access policy is created.

    ![Screenshot of Server Manager showing the new access policy for User1 in the Access Policies list.](../../media/create-an-access-policy/ipam_createap_09a.jpg)