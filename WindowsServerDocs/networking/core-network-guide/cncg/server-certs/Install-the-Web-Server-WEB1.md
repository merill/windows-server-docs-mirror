---
title: Install the Web Server WEB1 | Microsoft Learn
description: Learn how to install the Web Server (IIS) server role.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/cncg/server-certs/install-the-web-server-web1
platformId: 84e89fc9-9a35-0ad5-4b4d-8efe89439506
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: networking
ms.update-cycle: 1095-days
ms.topic: tutorial
ms.author: roharwoo
author: robinharwood
ms.date: 2020-08-07T00:00:00Z
document_id: 021059e3-0b8b-aec2-b6eb-9cde6e8b3897
document_version_independent_id: 2fab2a3d-fa3f-1dff-461f-94787008b933
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/core-network-guide/cncg/server-certs/Install-the-Web-Server-WEB1.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/core-network-guide/cncg/server-certs/install-the-web-server-web1
moniker_range_name: ''
source_path: WindowsServerDocs/networking/core-network-guide/cncg/server-certs/Install-the-Web-Server-WEB1.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/core-network-guide/cncg/server-certs/Install-the-Web-Server-WEB1.md
---

# Install the Web Server WEB1

The Web Server (IIS) role in Windows Server 2016 provides a secure, easy-to-manage, modular and extensible platform for reliably hosting websites, services, and applications. With IIS, you can share information with users on the Internet, an intranet, or an extranet. IIS is a unified web platform that integrates IIS, ASP.NET, FTP services, PHP, and Windows Communication Foundation (WCF).

When you deploy server certificates, your Web server provides you with a location where you can publish the certificate revocation list (CRL) for your certification authority (CA). After publication, the CRL is accessible to all computers on your network so that they can use this list during the authentication process to verify that certificates presented by other computers are not revoked.

If a certificate is on the CRL as revoked, the authentication effort fails and your computer is protected from trusting an entity that has a certificate that is no longer valid.

Before you install the Web Server (IIS) role, ensure that you have configured the server name and IP address and have joined the computer to the domain.

## To install the Web Server (IIS) server role

To complete this procedure, you must be a member of the **Administrators** group.

Note

To perform this procedure by using Windows PowerShell, open PowerShell, type the following command, and then press ENTER. `Install-WindowsFeature Web-Server -IncludeManagementTools`

1. In Server Manager, click **Manage**, and then click **Add Roles and Features**. The Add Roles and Features Wizard opens.
2. In **Before You Begin**, click **Next**.

**Note** The **Before You Begin** page of the Add Roles and Features Wizard is not displayed if you have previously run the Add Roles and Features Wizard and you selected **Skip this page by default** at that time.

1. On the **Installation Type** page, click **Next**.
2. On the **Server selection** page, click **Next**.
3. On the **Server roles** page, select **Web Server (IIS)**, and then click **Next**.
4. Click **Next** until you have accepted all of the default web server settings, and then click **Install**.
5. Verify that all installations were successful, and then click **Close**.