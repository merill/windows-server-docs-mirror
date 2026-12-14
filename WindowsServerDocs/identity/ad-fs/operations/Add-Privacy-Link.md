---
title: Add Privacy Link | Microsoft Learn
description: 'Learn more about: Add Privacy Link'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/operations/add-privacy-link
platformId: 8a56e8af-4e04-5e65-fc00-0e6e6b177f7f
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
document_id: fc317681-3541-f5ef-1e46-cdc6f4bb1e35
document_version_independent_id: 6b1fa0a7-a697-5b40-ce85-e7552b085261
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/operations/Add-Privacy-Link.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/operations/add-privacy-link
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/operations/Add-Privacy-Link.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/operations/Add-Privacy-Link.md
---

# Add Privacy Link

To add the privacy link that is displayed on the sign-in page, use the following Windows PowerShell cmdlet and syntax.

![add privacy link](media/ad-fs-user-sign-in-customization/adfs_blue_custom2.png)

`Set-AdfsGlobalWebContent -PrivacyLink https://fs1.contoso.com/privacy/ -PrivacyLinkText Privacy`

Important

The `linkText` parameter in this cmdlet is not required unless you use another value than the default, which is *Privacy*. The advantage of using the default is that the pages are localized to all client locales. After the sign-in page is customized, the customization takes precedence; therefore, you should customize for all languages that you want to support. All customized content takes a locale parameter. When you configure localized content, you should configure it with a country-less locale first, for example, "en", before you configure country and region-specific locale, such as "en-us".

## Additional references

[AD FS User Sign-in Customization](ad-fs-user-sign-in-customization)