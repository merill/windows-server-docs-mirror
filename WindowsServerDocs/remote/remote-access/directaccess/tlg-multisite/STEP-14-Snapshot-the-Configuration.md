---
title: STEP 14 Snapshot the Configuration | Microsoft Learn
description: Learn how to save a snapshot of the DirectAccess multisite test lab configuration.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/remote/remote-access/directaccess/tlg-multisite/step-14-snapshot-the-configuration
platformId: 70ed5072-4f3e-779e-c995-67172660f609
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
document_id: 5e0db4d6-e1eb-72e9-2f48-21df7863754a
document_version_independent_id: 01cf4dd6-3ea6-80c1-a38f-9001f2aee8f7
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/remote/remote-access/directaccess/tlg-multisite/STEP-14-Snapshot-the-Configuration.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: remote/remote-access/directaccess/tlg-multisite/step-14-snapshot-the-configuration
moniker_range_name: ''
source_path: WindowsServerDocs/remote/remote-access/directaccess/tlg-multisite/STEP-14-Snapshot-the-Configuration.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/remote/remote-access/directaccess/tlg-multisite/STEP-14-Snapshot-the-Configuration.md
---

# STEP 14 Snapshot the Configuration

This completes the DirectAccess multisite test lab. To save this configuration so that you can quickly return to a working DirectAccess multisite configuration from which you can test other DirectAccess modular test lab guides, test lab guide extensions, or for your own experimentation and learning, do the following:

1. On all physical computers or virtual machines in the test lab, close all windows and then perform a graceful shutdown.
2. If your lab is based on virtual machines, save a snapshot of each virtual machine and name the snapshots TLG DirectAccess Multisite. If your lab uses physical computers, create disk images to save the DirectAccess test lab configuration.