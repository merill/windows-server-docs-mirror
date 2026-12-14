---
title: Deploy Remote Access in a Multi-Forest Environment | Microsoft Learn
description: Learn about the planning and configuration steps for a multi-forest deployment; including when one-time password (OTP) authentication is used.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/remote/remote-access/ras/multi-forest/deploy-remote-access-in-a-multi-forest-environment
platformId: 04cce986-cb34-8cca-8bbb-436e849d79b1
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: remote
ms.update-cycle: 1095-days
ms.topic: install-set-up-deploy
ms.author: roharwoo
author: robinharwood
ms.date: 2020-08-07T00:00:00Z
document_id: 02ab59b9-1795-32aa-18cf-52162c333d1f
document_version_independent_id: 7903a636-5c9e-3fea-1083-97a0e0e46466
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/remote/remote-access/ras/multi-forest/Deploy-Remote-Access-in-a-Multi-Forest-Environment.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: remote/remote-access/ras/multi-forest/deploy-remote-access-in-a-multi-forest-environment
moniker_range_name: ''
source_path: WindowsServerDocs/remote/remote-access/ras/multi-forest/Deploy-Remote-Access-in-a-Multi-Forest-Environment.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/remote/remote-access/ras/multi-forest/Deploy-Remote-Access-in-a-Multi-Forest-Environment.md
---

# Deploy Remote Access in a Multi-Forest Environment

The Remote Access configuration tools (the Remote Access Management console and the Windows PowerShell cmdlets) are designed to work well in a single forest environment containing one or more domains. However, when Remote Access is deployed in a multi-forest environment, the Remote Access administrator must perform some manual configuration for a successful deployment. This guide describes the planning and configuration steps for a multi-forest deployment; including when one-time password (OTP) authentication is used.

- [Plan a multiforest deployment](plan-a-multi-forest-deployment)
- [Configure a multiforest deployment](configure-a-multi-forest-deployment)