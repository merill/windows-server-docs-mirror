---
title: Verify your Windows Server 2012 R2 Federation Server is Operational | Microsoft Learn
description: 'Learn more about: Verify your Windows Server 2012 R2 Federation Server is Operational'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/deployment/verify-your-windows-server-2012-r2-federation-server-is-operational
platformId: 7a3bf304-8e58-91df-a9fe-1eeddc2b389e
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
ms.topic: how-to
document_id: dc674ccb-45bf-5c53-16a6-b0a1f5c6a956
document_version_independent_id: 0ae72a4f-9b2c-76f6-c56d-680559521ad7
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/deployment/Verify-your-Windows-Server-2012-R2-Federation-Server-Is-Operational.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/deployment/verify-your-windows-server-2012-r2-federation-server-is-operational
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/deployment/Verify-your-Windows-Server-2012-R2-Federation-Server-Is-Operational.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/deployment/Verify-your-Windows-Server-2012-R2-Federation-Server-Is-Operational.md
---

# Verify your Windows Server 2012 R2 Federation Server is Operational

You can use the following procedures to verify that a federation server is operational; that is, that any client on the same network can reach a new federation server.

Membership in **Users**, **Backup Operators**, **Power Users**, **Administrators** or equivalent, on the local computer is the minimum required to complete this procedure. Review details about using the appropriate accounts and group memberships at [Local and Domain Default Groups](/en-us/previous-versions/orphan-topics/ws.10/dd728026%28v=ws.10%29).

### Procedure 1: To verify that a federation server is operational

1. To verify that Internet Information Services (IIS) is configured correctly on the federation server, log on to a client computer that is located in the same forest as the federation server.
2. Open a browser window, in the address bar type the federation server's DNS host name, and then append /adfs/fs/federationserverservice.asmx to it for the new federation server, for example:

    **https://fs1.fabrikam.com/adfs/fs/federationserverservice.asmx**
3. Press ENTER, and then complete the next procedure on the federation server computer. If you see the message **There is a problem with this website's security certificate**, click **Continue to this website**.

    The expected output is a display of XML with the service description document. If this page appears, IIS on the federation server is operational and serving pages successfully.

Membership in **Administrators**, or equivalent, on the local computer is the minimum required to complete this procedure. Review details about using the appropriate accounts and group memberships at [Local and Domain Default Groups](/en-us/previous-versions/orphan-topics/ws.10/dd728026%28v=ws.10%29).

### Procedure 2: To verify that a federation server is operational

1. Log on to the new federation server as an administrator.
2. On the **Start** screen, type**Event Viewer**, and then press ENTER.
3. In the details pane, double-click **Applications and Services Logs**, double-click **AD FS Eventing**, and then click **Admin**.
4. In the **Event ID** column, look for event ID 100. If the federation server is configured properly, you see a new event—in the Application log of Event Viewer—with the event ID 100. This event verifies that the federation server was able to successfully communicate with the Federation Service.