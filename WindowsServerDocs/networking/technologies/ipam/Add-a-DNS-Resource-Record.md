---
title: Add a DNS Resource Record | Microsoft Learn
description: Learn how to add one or more new DNS resource records by using the IPAM client console.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/technologies/ipam/add-a-dns-resource-record
platformId: b0e70c5a-5f12-4765-ccdf-409695390627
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
author: robinharwood
ms.author: roharwoo
ms.date: 2020-08-07T00:00:00Z
ai-usage: ai-assisted
ms.custom: sfi-image-nochange
document_id: d9bcb324-7723-e93a-2258-52bb1e06ae1d
document_version_independent_id: ee86e970-d7c2-f12b-28af-f349fbc7ce0c
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/technologies/ipam/Add-a-DNS-Resource-Record.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/technologies/ipam/add-a-dns-resource-record
moniker_range_name: ''
source_path: WindowsServerDocs/networking/technologies/ipam/Add-a-DNS-Resource-Record.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/technologies/ipam/Add-a-DNS-Resource-Record.md
---

# Add a DNS Resource Record

You can use this topic to add one or more new DNS resource records by using the IPAM client console.

Membership in **Administrators**, or equivalent, is the minimum required to perform this procedure.

## To add a DNS resource record

1. In Server Manager, select **IPAM**. The IPAM client console appears.
2. In the navigation pane, in **MONITOR AND MANAGE**, select **DNS Zones**. The navigation pane divides into upper and lower navigation panes.
3. In the lower navigation pane, select **Forward Lookup**. The display pane search results show all IPAM-managed DNS forward lookup zones. Open the shortcut menu for the zone where you want to add a resource record, and then select **Add DNS resource record**.

    ![Screenshot of the IPAM Forward Lookup pane with the Add DNS resource record option selected for the redmond.contoso.com zone.](../../media/add-a-dns-resource-record/ipam_dnsrr_01.jpg)
4. The **Add DNS Resource Records** dialog box opens. In **Resource record properties**, select **DNS server** and select the DNS server where you want to add one or more new resource records. In **Configure DNS resource records**, select **New**.

    ![Screenshot of the Add DNS Resource Records dialog with a DNS server selected and the New button highlighted.](../../media/add-a-dns-resource-record/ipam_dnsrr_02.jpg)
5. The dialog box expands to reveal **New Resource Record**. Select **Resource record type**.

    ![Screenshot of the expanded Add DNS Resource Records dialog with the Resource record type list ready to open.](../../media/add-a-dns-resource-record/ipam_dnsrr_03.jpg)
6. The list of resource record types appears. Select the resource record type that you want to add.

    ![Screenshot of the Resource record type list showing DNS record types available for selection.](../../media/add-a-dns-resource-record/ipam_dnsrr_04.jpg)
7. In **New Resource Record**, in **Name**, type a resource record name. In **IP Address**, type an IP address, and then select the resource record properties that are appropriate for your deployment. Select **Add Resource Record**.

    ![Screenshot of the New Resource Record section configured to add an A record named hostTemp with IP address 10.1.70.35.](../../media/add-a-dns-resource-record/ipam_dnsrr_06.jpg)
8. If you don't want to create more resource records, select **OK**. If you want to create more resource records, select **New**.

    ![Screenshot of the resource record properties showing the new hostTemp A record and the New button selected.](../../media/add-a-dns-resource-record/ipam_dnsrr_r2_01.jpg)
9. The dialog box expands to reveal **New Resource Record**. Select **Resource record type**. The list of resource record types appears. Select the resource record type that you want to add.
10. In **New Resource Record**, in **Name**, type a resource record name. In **IP Address**, type an IP address, and then select the resource record properties that are appropriate for your deployment. Select **Add Resource Record**.

    ![Screenshot of the New Resource Record section configured to add an MX record with mail server priority 10.](../../media/add-a-dns-resource-record/ipam_dnsrr_r2_02.jpg)
11. If you want to add more resource records, repeat the process for creating records. When you're done creating new resource records, select **Apply**.

    ![Screenshot of the resource record properties listing the hostTemp A record and MxTemp MX record with Apply highlighted.](../../media/add-a-dns-resource-record/ipam_dnsrr_r2_03.jpg)
12. The **Add Resource Record** dialog box displays a resource records summary while IPAM creates the resource records on the DNS server that you specified. When the records are successfully created, the **Status** of the record is **Success**.

    ![Screenshot of the Add Resource Record summary showing Success for two Create DNS resource record tasks.](../../media/add-a-dns-resource-record/ipam_dnsrr_r2_04.jpg)
13. Select **OK**.