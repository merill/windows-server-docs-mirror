---
title: Add Home Link | Microsoft Learn
description: 'Learn more about: Add Home Link'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/operations/add-home-link
platformId: ce7a31fd-500e-440e-e357-22ac746cf781
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: ad-fs
ms.update-cycle: 1095-days
ms.author: justinha
author: Justinha
ms.date: 2024-02-13T00:00:00Z
ms.topic: how-to
document_id: 208bca81-52d6-599d-4cb2-32ef0da56f28
document_version_independent_id: c47a0088-e591-6804-ca88-ea48679a09a1
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/operations/Add-Home-Link.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/operations/add-home-link
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/operations/Add-Home-Link.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/operations/Add-Home-Link.md
---

# Add Home Link

To add the home link that is displayed on the sign-in page, use the following Windows PowerShell cmdlet and syntax.

![add home link](media/ad-fs-user-sign-in-customization/adfs_blue_custom2.png)

`Set-AdfsGlobalWebContent -HomeLink https://fs1.contoso.com/home/ -HomeLinkText Home `

Important

The `linkText` parameter in this cmdlet is not required unless you use another value than the default, which is *Home*. The advantage of using the default is that they are localized to all client locales. after the sign-in page is customized, the customization takes precedence; therefore, you should customize for all languages that you want to support.

## Additional references

[AD FS User Sign-in Customization](ad-fs-user-sign-in-customization)