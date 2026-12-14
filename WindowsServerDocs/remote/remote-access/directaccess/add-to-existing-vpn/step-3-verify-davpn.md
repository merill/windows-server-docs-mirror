---
title: Step 3 Verify the Remote Access (VPN) Deployment | Microsoft Learn
description: Learn how to verify that you have correctly configured your DirectAccess deployment.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/remote/remote-access/directaccess/add-to-existing-vpn/step-3-verify-davpn
platformId: 96fd05a4-9975-f2a0-4489-7391e51d95aa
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
document_id: ebd31262-da59-820e-56df-8d438346b69b
document_version_independent_id: 33cfd1d8-b514-e40b-42ae-90f29d31017c
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/remote/remote-access/directaccess/add-to-existing-vpn/step-3-verify-davpn.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: remote/remote-access/directaccess/add-to-existing-vpn/step-3-verify-davpn
moniker_range_name: ''
source_path: WindowsServerDocs/remote/remote-access/directaccess/add-to-existing-vpn/step-3-verify-davpn.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/remote/remote-access/directaccess/add-to-existing-vpn/step-3-verify-davpn.md
---

# Step 3 Verify the Remote Access (VPN) Deployment

This topic describes how to verify that you have correctly configured your DirectAccess deployment.

### To verify access to internal resources through DirectAccess

1. Connect a DirectAccess client computer to the corporate network and obtain the group policy.
2. Click the **Network connections** icon in the notification area to access the DA Media Manager.
3. Click the **DirectAccess Connection**, and you will see that the status is **Connected Locally**.
4. Connect the client computer to the external network and attempt to access internal resources.

    You should be able to access all corporate resources.