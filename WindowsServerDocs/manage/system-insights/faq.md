---
title: System Insights FAQ | Microsoft Learn
description: System Insights FAQ
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/manage/system-insights/faq
platformId: 17fc486a-eeac-b7ac-1695-7936c9ae06d6
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: manage
ms.update-cycle: 1095-days
ms.topic: faq
author: robinharwood
ms.author: roharwoo
ms.date: 2025-06-09T00:00:00Z
document_id: 91655a60-442e-01a9-0f2a-567d7408bdb2
document_version_independent_id: 2c686535-0be2-0aed-6a82-7e2c2a72f2f8
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/manage/system-insights/faq.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../administration/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: manage/system-insights/faq
moniker_range_name: ''
source_path: WindowsServerDocs/manage/system-insights/faq.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/manage/system-insights/faq.md
---

# System Insights FAQ

## How can you use System Insights with Azure Monitor or System Center Operations Manager?

[Azure Monitor](https://azure.microsoft.com/services/monitor/) and [System Center Operations Manager](/en-us/system-center/scom/welcome?view=sc-om-1807&amp;preserve-view=true) provide operational information across your deployments to help you manage your infrastructure. System Insights, in contrast, is a Windows Server feature that introduces local predictive analytics capabilities. Together, System Insights and Azure Monitor or SCOM can help surface the predictions across a population of devices:

Azure Monitor or SCOM can key off the events created by System Insights, as System Insights outputs the result of each prediction to the event log. They can surface these machine-specific predictions across a fleet of Windows Servers, enabling you to have a unified view of these predictions across a group of server instances.

See the channel and event IDs for each prediction in [retrieve capability results](managing-capabilities#retrieve-capability-results).

## How does System Insights relate to Windows ML?

[Windows ML](/en-us/windows/uwp/machine-learning/) is a platform that enables developers to import and score pre-trained machine learning models on Windows devices. These models benefit from hardware acceleration, and they can be scored locally.

System Insights is a feature in Windows Server 2019 that offers local predictive capabilities together with a complete management experience, including PowerShell and Windows Admin Center integration.

## Can I use System Insights for my cluster?

Yes. System Insights can independently run on each individual failover cluster node, and the default behavior of System Insights forecasts usage across local storage, volume, CPU, and networking. **You can also enable forecasting for clustered storage**, so the storage forecasting capabilities predict usage for clustered volumes and storage. You can manage these settings in Windows Admin Center or PowerShell.

## How expensive is it to run the default capabilities?

Each default capability is inexpensive to run. Each capability takes longer to run as you collect more data, but they typically should complete in a few seconds.