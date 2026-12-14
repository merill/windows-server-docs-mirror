---
title: STEP 3 Configure DC1 | Microsoft Learn
description: Learn how to verify that User1 has a User Principal Name defined on DC1.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/remote/remote-access/directaccess/tlg-otp-securid/step-3-configure-dc1
platformId: 1cc50e50-6994-3d16-b43e-132021b4b94a
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: remote
ms.update-cycle: 1095-days
ms.topic: how-to
ms.author: roharwoo
author: robinharwood
ms.date: 2020-08-07T00:00:00Z
document_id: caf775bb-092c-f2cf-bc15-8c6834795b0f
document_version_independent_id: 27607dd1-4561-01a3-1967-03ca249cbebc
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/remote/remote-access/directaccess/tlg-otp-securid/STEP-3-Configure-DC1.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: remote/remote-access/directaccess/tlg-otp-securid/step-3-configure-dc1
moniker_range_name: ''
source_path: WindowsServerDocs/remote/remote-access/directaccess/tlg-otp-securid/STEP-3-Configure-DC1.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/remote/remote-access/directaccess/tlg-otp-securid/STEP-3-Configure-DC1.md
---

# STEP 3 Configure DC1

DC1 acts as a domain controller, DNS server, and DHCP server for the corp.contoso.com domain. Configure DC1 as follows:

## Verify User1 has a User Principal Name defined on DC1

1. On DC1, open Server Manager, and click **AD DS** in the left pane. Right-click **DC1** and select **Active Directory Users and Computers**. In the left pane expand **corp.contoso.com\Users**, and double-click User1.
2. On the **Account** tab verify that **User logon name** is set to User1. If not, then enter **User1** in the **User logon name** field.
3. Click **OK**. Close the **Active Directory Users and Computers** console.