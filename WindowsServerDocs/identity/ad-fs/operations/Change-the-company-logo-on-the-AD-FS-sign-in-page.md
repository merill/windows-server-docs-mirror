---
title: Changing the company logo on the AD FS sign-in page | Microsoft Learn
description: 'Learn more about: Changing the company logo on the AD FS sign-in page'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/operations/change-the-company-logo-on-the-ad-fs-sign-in-page
platformId: 21b31de4-d548-847f-2449-7b811d69f08c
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
document_id: cb606be2-82cd-d2f8-37b6-01d0f9ba039c
document_version_independent_id: b6eb4b5d-7188-cf4d-8c10-1fbc00ad09f2
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/operations/Change-the-company-logo-on-the-AD-FS-sign-in-page.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/operations/change-the-company-logo-on-the-ad-fs-sign-in-page
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/operations/Change-the-company-logo-on-the-AD-FS-sign-in-page.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/operations/Change-the-company-logo-on-the-AD-FS-sign-in-page.md
---

# Changing the company logo on the AD FS sign-in page

## Change company logo

To change the logo of the company that is displayed on the sign-in page, use the following PowerShell Windows PowerShell cmdlet and syntax.

![change logo](media/ad-fs-user-sign-in-customization/adfs_blue_custom2.png)

Important

We recommend the dimensions for the logo to be 260x35 @ 96 dpi with a file size of no greater than 10 KB.

```powershell
Set-AdfsWebTheme -TargetName default -Logo @{path="c:\Contoso\logo.png"}
```

Note

The `TargetName` parameter is required. The default theme that is released with AD FS is named *default*.

## Additional references

[AD FS User Sign-in Customization](ad-fs-user-sign-in-customization)