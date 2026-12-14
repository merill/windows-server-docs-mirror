---
title: View Roles and Role Permissions | Microsoft Learn
description: Learn how to view Access Control user roles in the IPAM client console.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/technologies/ipam/view-roles-and-role-permissions
platformId: d6ae8417-1f11-82fe-452c-ecd2116334d7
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
document_id: 4c9d275f-1d30-c364-ecc2-a29c369ac094
document_version_independent_id: e714cc54-f979-1488-519e-0347441cb3b2
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/technologies/ipam/View-Roles-and-Role-Permissions.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/technologies/ipam/view-roles-and-role-permissions
moniker_range_name: ''
source_path: WindowsServerDocs/networking/technologies/ipam/View-Roles-and-Role-Permissions.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/technologies/ipam/View-Roles-and-Role-Permissions.md
---

# View Roles and Role Permissions

You can use this topic to view Access Control user roles in the IPAM client console.

Membership in **Administrators**, or equivalent, is the minimum required to perform this procedure.

### To view Access Control roles

1. In Server Manager, click **IPAM**. The IPAM client console appears.
2. In the navigation pane, click **ACCESS CONTROL**.
3. In the lower navigation pane, click **Roles**. In the display pane, the roles are listed.

    ![In the display pane the roles are listed](../../media/view-roles-and-role-permissions/ipam_viewroles_01.jpg)
4. Select the role whose permissions you want to view. In the lower details pane, the operations that are permitted for the role are displayed.

    ![View role permissions](../../media/view-roles-and-role-permissions/ipam_viewroles_02.jpg)