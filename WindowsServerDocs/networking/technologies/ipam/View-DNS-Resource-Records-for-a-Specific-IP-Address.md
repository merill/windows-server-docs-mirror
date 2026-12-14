---
title: View DNS Resource Records for a Specific IP Address | Microsoft Learn
description: Learn how to view the DNS resource records that are associated with the IP Address that you choose.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/technologies/ipam/view-dns-resource-records-for-a-specific-ip-address
platformId: bce6562a-b86e-6151-f0bc-9faa18b67992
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
ms.date: 2020-08-07T00:00:00Z
ms.custom: sfi-image-nochange
document_id: c1afbc14-c683-36ee-2637-a77cded49e90
document_version_independent_id: e0ea22b6-e432-5a77-ca55-3aa4ab761759
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/technologies/ipam/View-DNS-Resource-Records-for-a-Specific-IP-Address.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/technologies/ipam/view-dns-resource-records-for-a-specific-ip-address
moniker_range_name: ''
source_path: WindowsServerDocs/networking/technologies/ipam/View-DNS-Resource-Records-for-a-Specific-IP-Address.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/technologies/ipam/View-DNS-Resource-Records-for-a-Specific-IP-Address.md
---

# View DNS Resource Records for a Specific IP Address

You can use this topic to view the DNS resource records that are associated with the IP Address that you choose.

Membership in **Administrators**, or equivalent, is the minimum required to perform this procedure.

### To view resource records for an IP Address

1. In Server Manager, click **IPAM**. The IPAM client console appears.
2. In the navigation pane, in **IP ADDRESS SPACE**, click **IP Address Inventory**. In the lower navigation pane, click either **IPv4** or **IPv6**. The IP address inventory appears in the display pane search view. Locate and select the IP address whose DNS resource records you want to view.

    ![View IP address inventory](../../media/view-dns-resource-records-for-a-specific-ip-address/ipam_ipinventory_01.jpg)
3. In the display pane **Details View**, click **DNS resource records**. The resource records that are associated with the selected IP address are displayed.

    ![View DNS resource records](../../media/view-dns-resource-records-for-a-specific-ip-address/ipam_ipinventory_02.jpg)