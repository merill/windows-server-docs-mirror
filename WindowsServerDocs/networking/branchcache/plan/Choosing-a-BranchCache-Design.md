---
title: Choosing a BranchCache Design | Microsoft Learn
description: Learn how to learn about BranchCache modes and to select the best modes for your deployment.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/branchcache/plan/choosing-a-branchcache-design
platformId: d0a5939e-bad4-37bf-abea-94bddb0fa44d
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: networking
ms.update-cycle: 1095-days
ms.topic: how-to
ms.author: roharwoo
author: robinharwood
ms.date: 2021-01-05T00:00:00Z
document_id: dfc4e34c-6c6e-093d-2af9-af41d7edfb43
document_version_independent_id: 6a7a3dc7-6dcb-4084-ab65-df7e3d30cdd7
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/branchcache/plan/Choosing-a-BranchCache-Design.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/branchcache/plan/choosing-a-branchcache-design
moniker_range_name: ''
source_path: WindowsServerDocs/networking/branchcache/plan/Choosing-a-BranchCache-Design.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/branchcache/plan/Choosing-a-BranchCache-Design.md
---

# Choosing a BranchCache Design

You can use this topic to learn about BranchCache modes and to select the best modes for your deployment.

You can use this guide to deploy BranchCache in the following modes and mode combinations.

- All branch offices are configured for distributed cache mode.
- All branch offices are configured for hosted cache mode and have a hosted cache server on site.
- Some branch offices are configured for distributed cache mode and some branch offices have a hosted cache server on site and are configured for hosted cache mode.

The following illustration depicts a dual mode installation, with one branch office configured for distributed cache mode and one branch office configured for hosted cache mode.

![Choosing a BranchCache design](../../media/choosing-a-branchcache-design/bc_new_modes.jpg)

Before you deploy BranchCache, select the mode you prefer for each branch office in your organization.