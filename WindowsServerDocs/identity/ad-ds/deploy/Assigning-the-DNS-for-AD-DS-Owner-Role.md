---
title: DNS for AD DS Owner Role | Microsoft Learn
description: Information about the DNS for AD DS Owner role.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/assigning-the-dns-for-ad-ds-owner-role
platformId: cc8ba3ed-f13a-b6fe-3e9a-0e2b2328bfb4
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
document_id: 3b278b39-8437-1886-ab8e-264370673776
document_version_independent_id: 10a3d7bb-4673-c53d-1310-55204018af60
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-ds/deploy/Assigning-the-DNS-for-AD-DS-Owner-Role.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-ds/deploy/assigning-the-dns-for-ad-ds-owner-role
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-ds/deploy/Assigning-the-DNS-for-AD-DS-Owner-Role.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-ds/deploy/Assigning-the-DNS-for-AD-DS-Owner-Role.md
---

# DNS for AD DS Owner Role

The DNS for AD DS owner of the forest is a person (or group of people) who is responsible for overseeing the deployment of the DNS for AD DS infrastructure and for making sure that (if necessary) domain names are registered with the proper Internet authorities. The forest owner assigns a Domain Name System (DNS) for Active Directory Domain Services (AD DS) owner for the forest.

The DNS for AD DS owner is responsible for the DNS for AD DS design for the forest. If your organization is currently operating a DNS Server service, the DNS designer for the existing DNS Server service works with the DNS for AD DS owner to delegate the forest root DNS name to DNS servers running on domain controllers.

The DNS for AD DS owner for the forest also maintains contact with the Dynamic Host Configuration Protocol (DHCP) group and the DNS group of the organization and coordinates the plans of the individual DNS owners of each domain in the forest (if any) with these groups. The DNS owner for the forest ensures that the DHCP and DNS groups are involved in the DNS for AD DS design process so that each group is aware of the DNS design plan and can provide input early.