---
title: Add sign-in page description | Microsoft Learn
description: 'Learn more about: Add sign-in page description'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/operations/add-sign-in-page-description
platformId: 7ae14956-508c-b668-7fc6-063db007fb3d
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
document_id: b3c565f2-5c90-0b8d-3c4b-a58e0fd3bc42
document_version_independent_id: 69ca47f6-1342-7450-e92a-79d9a81f89a8
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/operations/Add-sign-in-page-description.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/operations/add-sign-in-page-description
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/operations/Add-sign-in-page-description.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/operations/Add-sign-in-page-description.md
---

# Add sign-in page description

## To Add sign-in page description

To add a sign-in page description to the sign-in page, use the following Windows PowerShell cmdlet and syntax.

![add sign in description](media/ad-fs-user-sign-in-customization/adfs_blue_custom2.png)

```powershell
Set-AdfsGlobalWebContent -SignInPageDescriptionText "<p>Sign-in to Contoso requires device registration. Click <A href='http://fs1.contoso.com/deviceregistration/'>here</A> for more information.</p>"
```

Important

The string for the `SignInPageDescriptionText` parameter supports both pure HTML with the tags and without. Therefore, you can also run the following cmdlet without using the &lt;p&gt; tag. `Set-AdfsGlobalWebContent -SignInPageDescriptionText "Sign-in to Contoso requires device registration. Click <A href='http://fs1.contoso.com/deviceregistration/'>here</A> for more information." `

After the sign-in page is customized, the customization takes precedence; therefore, you should customize for all languages that you want to support. All customized content takes a locale parameter. When you configure localized content, it should be configured with a country-less locale first, for example, "en", before you configure country and region-specific locale such as "en-us".

## Additional references

[AD FS User Sign-in Customization](ad-fs-user-sign-in-customization)