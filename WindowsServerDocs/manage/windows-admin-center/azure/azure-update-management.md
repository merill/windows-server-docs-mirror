---
title: Use Windows Admin Center to manage operating system updates with Azure Update Management | Microsoft Learn
description: Use Windows Admin Center (Project Honolulu) to set up Azure Update Management to manage OS updates.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/azure/azure-update-management
platformId: 5fecc40f-ea4d-f02d-79c9-22b25ebb6899
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: windows-admin-center
ms.update-cycle: 365-days
feedback_product_url: https://aka.ms/wacfeedback
ms.topic: how-to
author: robinharwood
ms.author: roharwoo
ms.date: 2021-10-18T00:00:00Z
document_id: 7ddde58c-b128-33ab-6c1d-dec6c4590455
document_version_independent_id: f7816f53-51bd-a908-5097-15c6e65f6e27
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/manage/windows-admin-center/azure/azure-update-management.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: manage/windows-admin-center/azure/azure-update-management
moniker_range_name: ''
source_path: WindowsServerDocs/manage/windows-admin-center/azure/azure-update-management.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/manage/windows-admin-center/azure/azure-update-management.md
---

# Use Windows Admin Center to manage operating system updates with Azure Update Management

[Learn more about Azure integration with Windows Admin Center.](./)

Azure Update Management is a solution in Azure Automation that allows you to manage updates and patches for multiple machines from a single place, rather than on a per-server basis. With Azure Update Management, you can quickly assess the status of available updates, schedule installation of required updates, and review deployment results to verify updates that apply successfully. This is possible whether your machines are Azure virtual machines (VMs), hosted by other cloud providers, or on premises. [Learn more about Azure Update Management](/en-us/azure/automation/update-management/overview).

With Windows Admin Center, you can easily set up and use Azure Update Management to keep your managed servers up to date. If you don't already have a Log Analytics workspace in your Azure subscription, Windows Admin Center will automatically configure your server and create the necessary Azure resources in the subscription and location you specify. If you have an existing Log Analytics workspace, Windows Admin Center can automatically configure your server to consume updates from Azure Update Management.

To get started, go to the Updates tool in a server connection and select “Set up now”, and provide your preferences for the related Azure resources.

Once you've configured your server to be managed by Azure Update Management, you can access Azure Update Management by using the hyperlink provided in the Updates tool.

[Learn how to stop using Azure Update Management to update your server.](azure-monitor#disabling-monitoring)

Note that you must [register your Windows Admin Center gateway with Azure](azure-integration) before setting up Azure Update Management.