---
title: Purge Utilization Data | Microsoft Learn
description: Learn how to delete utilization data from the IPAM database.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/technologies/ipam/purge-utilization-data
platformId: 9d2aee62-8e92-cca5-42b8-c8aa5520dca4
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
document_id: 3ff9faf1-0f33-01f2-3406-aa2e0417c591
document_version_independent_id: 20529fb2-96f0-5e89-79c8-f28f8be88b52
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/technologies/ipam/Purge-Utilization-Data.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/technologies/ipam/purge-utilization-data
moniker_range_name: ''
source_path: WindowsServerDocs/networking/technologies/ipam/Purge-Utilization-Data.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/technologies/ipam/Purge-Utilization-Data.md
---

# Purge Utilization Data

You can use this topic to learn how to delete utilization data from the IPAM database.

You must be a member of **IPAM Administrators**, the local computer **Administrators** group, or equivalent, to perform this procedure.

## To purge the IPAM database

1. Open Server Manager, and then browse to the IPAM client interface.
2. Browse to one of the following locations: **IP Address Blocks**, **IP Address Inventory**, or **IP Address Range Groups**.
3. Click **TASKS**, and then click **Purge Utilization Data**. The **Purge Utilization Data** dialog box opens.
4. In **Purge all utilization data on or before**, click **Select a date**.
5. Choose the date for which you want to delete all database records both on and before that date.
6. Click **OK**. IPAM deletes all the records that you have specified.