---
title: Update password customization | Microsoft Learn
description: 'Learn more about: Update password customization'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/operations/update-password-customization
platformId: de4f298d-99ea-93e4-b31e-f1e83d73a489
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
ms.date: 2025-04-08T00:00:00Z
ms.topic: how-to
ms.custom: sfi-image-nochange
document_id: 1829a80f-b015-d8a8-c76a-7481e174bfff
document_version_independent_id: db62ce77-eba5-821d-099e-78b28619df6c
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/operations/Update-password-customization.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/operations/update-password-customization
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/operations/Update-password-customization.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/operations/Update-password-customization.md
---

# Update password customization

In some instances, users might not be able to connect to the corporate network to change their account password. This factor can be problematic especially for remote employees who might live far from the nearest corporate office. For these specific cases, the update password page can be used by only connecting to the Internet.

You can customize the update password page by providing your own description for the page.

To enable the password update page, go to AD FS Management under Endpoints. The endpoint for update password is located at the bottom under Other - /adfs/portal/updatepassword/. Once you have enabled the endpoint, you must restart the AD FS service. This must be done manually. If you expect using update password webpage externally, and when using Web Application Proxy, under the same option you need to enable it on the proxy (Enable on proxy). You can then navigate to `https://<fqdn>/adfs/portal/updatepassword/` on a workplace joined device and you should see the update password page.

![update](media/ad-fs-user-sign-in-customization/adfs_blue_custom5.png)

## Customize the Update Password page description

To customize the update password page description, use the following Windows PowerShell cmdlet and syntax.

```powershell
Set-AdfsGlobalWebContent -UpdatePasswordPageDescriptionText "This is the Contoso Update Password page."
```

## Additional references

[AD FS User Sign-in Customization](ad-fs-user-sign-in-customization)