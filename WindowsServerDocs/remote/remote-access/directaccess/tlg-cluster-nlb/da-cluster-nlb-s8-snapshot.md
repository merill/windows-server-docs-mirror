---
title: STEP 8 Snapshot the DirectAccess Cluster-NLB Configuration | Microsoft Learn
description: Learn how to create and save a snapshot of the DirectAccess Cluster-NLB configuration test lab.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/remote/remote-access/directaccess/tlg-cluster-nlb/da-cluster-nlb-s8-snapshot
platformId: 40d15cf3-3e5d-5e80-3685-62f495c40e09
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
document_id: 6088169a-8c3d-646b-89f9-e4a48f1f3881
document_version_independent_id: d7aaa69a-2181-48b8-8b12-2b52eb501930
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/remote/remote-access/directaccess/tlg-cluster-nlb/da-cluster-nlb-s8-snapshot.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: remote/remote-access/directaccess/tlg-cluster-nlb/da-cluster-nlb-s8-snapshot
moniker_range_name: ''
source_path: WindowsServerDocs/remote/remote-access/directaccess/tlg-cluster-nlb/da-cluster-nlb-s8-snapshot.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/remote/remote-access/directaccess/tlg-cluster-nlb/da-cluster-nlb-s8-snapshot.md
---

# STEP 8 Snapshot the DirectAccess Cluster-NLB Configuration

This completes the DirectAccess test lab. To save this configuration so that you can quickly return to a working DirectAccess with NLB cluster configuration from which you can test other DirectAccess modular test lab guides, test lab guide extensions, or for your own experimentation and learning, do the following:

1. On all physical computers or virtual machines in the test lab, close all windows and then perform a graceful shutdown.
2. If your lab is based on virtual machines, save a snapshot of each virtual machine and name the snapshots DirectAccess cluster and NLB. If your lab uses physical computers, create disk images to save the DirectAccess test lab configuration.