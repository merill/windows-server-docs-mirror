---
title: Domain Controller Location | Microsoft Learn
description: 'Learn more about: Domain Controller Location'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/domain-controller-location
platformId: 4483b833-74d1-fc77-4c40-28251b5fbb87
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: ad-ds
ms.update-cycle: 1095-days
author: robinharwood
ms.author: roharwoo
ms.date: 2025-05-12T00:00:00Z
ms.topic: concept-article
document_id: d1f14145-c34e-5b30-d078-5e2f2ad5eea9
document_version_independent_id: f2461ac6-8a43-5153-4976-63365beb8ce3
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-ds/plan/Domain-Controller-Location.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-ds/plan/domain-controller-location
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-ds/plan/Domain-Controller-Location.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-ds/plan/Domain-Controller-Location.md
---

# Domain Controller Location

Clients use Domain Name System (DNS) to locate domain controllers to complete operations such as processing logon requests or searching the directory for published resources. Domain controllers register a variety of records in DNS to help clients and other computers locate them. These records are collectively referred to as the locator records.

Domain controllers also use DNS to locate other domain controllers and to perform tasks such as replication. The process by which domain controllers locate other domain controllers is the same as the process by which clients locate domain controllers.