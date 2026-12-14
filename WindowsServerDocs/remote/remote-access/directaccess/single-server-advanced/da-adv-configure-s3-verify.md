---
title: Step 3 Verify the Advanced DirectAccess Deployment | Microsoft Learn
description: Learn how to verify that you have correctly configured your advanced DirectAccess deployment.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/remote/remote-access/directaccess/single-server-advanced/da-adv-configure-s3-verify
platformId: 8c767fa2-30bd-7ef4-b6fb-fb2a678e09c7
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
document_id: 9b08d342-487d-f1cd-6fec-78da7ccbf8c4
document_version_independent_id: a89cd6a3-ddf6-2b05-bbdb-445d3556fcca
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/remote/remote-access/directaccess/single-server-advanced/da-adv-configure-s3-verify.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: remote/remote-access/directaccess/single-server-advanced/da-adv-configure-s3-verify
moniker_range_name: ''
source_path: WindowsServerDocs/remote/remote-access/directaccess/single-server-advanced/da-adv-configure-s3-verify.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/remote/remote-access/directaccess/single-server-advanced/da-adv-configure-s3-verify.md
---

# Step 3 Verify the Advanced DirectAccess Deployment

This topic describes how to verify that you have correctly configured your DirectAccess deployment.

### To verify access to internal resources through DirectAccess

1. Connect a DirectAccess client computer to the corporate network and obtain the Group Policy Object.
2. Click the **Network connections** icon in the notification area to access the DirectAccess Media Manager.
3. Click **DirectAccess Connection**, and you will see that the status is **Connected Locally**.
4. Connect the client computer to the external network and attempt to access internal resources.

    You should be able to access all corporate resources.

## Previous step

- [Step 2: Configuring DirectAccess Servers](da-adv-configure-s2-servers)