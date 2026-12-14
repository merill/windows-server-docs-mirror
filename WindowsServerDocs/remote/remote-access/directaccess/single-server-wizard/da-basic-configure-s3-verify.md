---
title: Step 3 Verify Deployments | Microsoft Learn
description: Learn how to verify that you have correctly configured your basic DirectAccess deployment.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/remote/remote-access/directaccess/single-server-wizard/da-basic-configure-s3-verify
platformId: 190aefb3-4db2-e199-25b9-8694e573ee33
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
document_id: 8a24c914-d49b-ecd0-1407-bddc10741c00
document_version_independent_id: 29460e20-aa30-d39a-69c9-36ff58ebe15f
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/remote/remote-access/directaccess/single-server-wizard/da-basic-configure-s3-verify.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: remote/remote-access/directaccess/single-server-wizard/da-basic-configure-s3-verify
moniker_range_name: ''
source_path: WindowsServerDocs/remote/remote-access/directaccess/single-server-wizard/da-basic-configure-s3-verify.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/remote/remote-access/directaccess/single-server-wizard/da-basic-configure-s3-verify.md
---

# Step 3 Verify Deployments

This topic describes how to verify that you have correctly configured your basic DirectAccess deployment.

### To verify access to internal resources through DirectAccess

1. Connect a DirectAccess client computer to the corporate network and obtain the group policy.
2. Click the **Network connections** icon in the notification area to access the DA Media Manager.
3. Click the **DirectAccess Connection**, and you will see that the status is **Connected Locally**.
4. Connect the client computer to the external network and attempt to access internal resources.

    You should be able to access all corporate resources.

## Previous step

- [Step 2: Configure the DirectAccess Server](da-basic-configure-s2-server)