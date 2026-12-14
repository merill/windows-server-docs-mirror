---
title: DNS Policy Scenario Guide | Microsoft Learn
description: Learn how to use DNS policy to control how a DNS server processes name resolution queries based on different parameters that you define in policies.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/dns/deploy/dns-policy-scenario-guide
platformId: 8d25c256-55fd-da34-0cde-1eac500c42a5
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: networking
ms.update-cycle: 1095-days
ms.topic: example-scenario
ms.author: roharwoo
author: robinharwood
ms.date: 2021-01-05T00:00:00Z
document_id: 5b8df6bf-bf98-2b50-2e7d-5b1989538a8a
document_version_independent_id: bbff85f0-a45b-24f2-1dd4-ad0f21eea97f
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/dns/deploy/DNS-Policy-Scenario-Guide.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/dns/deploy/dns-policy-scenario-guide
moniker_range_name: ''
source_path: WindowsServerDocs/networking/dns/deploy/DNS-Policy-Scenario-Guide.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/dns/deploy/DNS-Policy-Scenario-Guide.md
---

# DNS Policy Scenario Guide

This guide is intended for use by DNS, network, and systems administrators.

DNS Policy is a new feature for DNS in Windows Server® 2016. You can use this guide to learn how to use DNS policy to control how a DNS server processes name resolution queries based on different parameters that you define in policies.

This guide contains DNS policy overview information, as well as specific DNS policy scenarios that provide you with instructions on how to configure DNS server behavior to accomplish your goals, including geo-location based traffic management for primary and secondary DNS servers, application high availability, split-brain DNS, and more.

This guide contains the following sections.

- [DNS Policies Overview](dns-policies-overview)
- [Use DNS Policy for Geo-Location Based Traffic Management with Primary Servers](primary-geo-location)
- [Use DNS Policy for Geo-Location Based Traffic Management with Primary-Secondary Deployments](primary-secondary-geo-location)
- [Use DNS Policy for Intelligent DNS Responses Based on the Time of Day](dns-tod-intelligent)
- [DNS Responses Based on Time of Day with an Azure Cloud App Server](dns-tod-azure-cloud-app-server)
- [Use DNS Policy for Split-Brain DNS Deployment](split-brain-dns-deployment)
- [Use DNS Policy for Split-Brain DNS in Active Directory](dns-sb-with-ad)
- [Use DNS Policy for Applying Filters on DNS Queries](apply-filters-on-dns-queries)
- [Use DNS Policy for Application Load Balancing](app-lb)
- [Use DNS Policy for Application Load Balancing With Geo-Location Awareness](app-lb-geo)