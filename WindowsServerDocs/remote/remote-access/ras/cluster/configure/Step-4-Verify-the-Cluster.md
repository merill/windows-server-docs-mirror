---
title: Step 4 Verify the Cluster | Microsoft Learn
description: Learn how to verify that you have correctly configured your DirectAccess cluster deployment.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/remote/remote-access/ras/cluster/configure/step-4-verify-the-cluster
platformId: f1e8d3da-3f73-d0b8-6652-c00c7d9f60e6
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
document_id: bd76f607-df82-8ba3-5109-2ace53edcfc5
document_version_independent_id: 4d2295fd-d6e5-5c9c-add1-48dc2049baff
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/remote/remote-access/ras/cluster/configure/Step-4-Verify-the-Cluster.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: remote/remote-access/ras/cluster/configure/step-4-verify-the-cluster
moniker_range_name: ''
source_path: WindowsServerDocs/remote/remote-access/ras/cluster/configure/Step-4-Verify-the-Cluster.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/remote/remote-access/ras/cluster/configure/Step-4-Verify-the-Cluster.md
---

# Step 4 Verify the Cluster

This topic describes how to verify that you have correctly configured your DirectAccess cluster deployment.

### To verify access to internal resources through the cluster

1. Connect a DirectAccess client computer to the corporate network and obtain the group policy.
2. Connect the client computer to the external network and attempt to access internal resources.

    You should be able to access all corporate resources.
3. Test connectivity through each server in the cluster by turning off, or disconnecting from the external network, all but one of the cluster servers. On the client computer, attempt to access corporate resources. Repeat the test on a different cluster server.

    You should be able to access all corporate resources through each cluster server.