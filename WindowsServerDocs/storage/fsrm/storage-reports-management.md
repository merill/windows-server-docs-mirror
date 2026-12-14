---
title: Storage Reports Management | Microsoft Learn
description: This article describes how to generate, schedule, and monitor storage reports
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/storage/fsrm/storage-reports-management
platformId: 68dc912d-e7b1-094c-6928-82d817682a62
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: storage
ms.update-cycle: 1095-days
ms.date: 2017-07-07T00:00:00Z
ms.topic: concept-article
author: robinharwood
ms.author: roharwoo
document_id: 06153a04-3ad4-7706-4a79-c10d776811df
document_version_independent_id: e83b9421-f071-4523-e20e-099d9db1c13b
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/storage/fsrm/storage-reports-management.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: storage/fsrm/storage-reports-management
moniker_range_name: ''
source_path: WindowsServerDocs/storage/fsrm/storage-reports-management.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/storage/fsrm/storage-reports-management.md
---

# Storage Reports Management

On the **Storage Reports Management** node of the File Server Resource Manager Microsoft^®^ Management Console (MMC) snap-in, you can perform the following tasks:

- Schedule periodic storage reports that allow you to identify trends in disk usage.
- Monitor attempts to save unauthorized files for all users or a selected group of users.
- Generate storage reports instantly.

For example, you can:

- Schedule a report that will run every Sunday at midnight, generating a list that includes the most recently accessed files from the previous two days. With this information, you can monitor weekend storage activity and plan server down-time that will have less impact on users who are connecting from home over the weekend.
- Run a report at any time to identify all duplicate files in a volume on a server so that disk space can be quickly reclaimed without losing any data.
- Run a Files by File Group report to identify how storage resources are segmented across different file groups
- Run a Files by Owner report to analyze how individual users are using shared storage resources.

This section includes the following topics:

- [Schedule a Set of Reports](schedule-set-of-reports)
- [Generate Reports on Demand](generate-reports-on-demand)

Note

To set e-mail notifications and certain reporting capabilities, you must first configure the general File Server Resource Manager options.

## Additional References

- [Setting File Server Resource Manager Options](setting-file-server-resource-manager-options)