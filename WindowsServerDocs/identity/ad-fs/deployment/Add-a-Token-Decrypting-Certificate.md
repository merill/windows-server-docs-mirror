---
title: Add a Token-Decrypting Certificate | Microsoft Learn
description: 'Learn more about: Add a Token-Decrypting Certificate'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/deployment/add-a-token-decrypting-certificate
platformId: f0e2ffb5-daee-b5f4-713b-5ed8b7ac25db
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
document_id: aff7e959-c8ed-c5ef-1284-c408130b2f54
document_version_independent_id: 0f8d1c0f-0356-a8f5-fc39-922aae37e3f6
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/deployment/Add-a-Token-Decrypting-Certificate.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/deployment/add-a-token-decrypting-certificate
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/deployment/Add-a-Token-Decrypting-Certificate.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/deployment/Add-a-Token-Decrypting-Certificate.md
---

# Add a Token-Decrypting Certificate

Federation servers use a token-decryption certificate when a relying party federation server must decrypt tokens that are issued with an older certificate after a new certificate is set as the primary decryption certificate. Active Directory Federation Services (AD FS) uses the Secure Sockets Layer (SSL) certificate for Internet Information Services (IIS) as the default decryption certificate.

Caution

Certificates used for token-decrypting are critical to the stability of the Federation Service. Because loss or unplanned removal of any certificates configured for this purpose can disrupt service, you should backup any certificates configured for this purpose.

You can use the following procedure to add the token-decrypting certificate to the AD FS Management snap-in from a file that you have exported.

Membership in **Administrators**, or equivalent, on the local computer is the minimum required to complete this procedure. Review details about using the appropriate accounts and group memberships at [Local and Domain Default Groups](/en-us/previous-versions/orphan-topics/ws.10/dd728026%28v=ws.10%29) (http://go.microsoft.com/fwlink/?LinkId=83477).

### To add a token-decrypting certificate

1. On the **Start** screen, type**AD FS Management**, and then press ENTER.
2. In the console tree, double-click **Service**, and then click **Certificates**.
3. In the **Actions** pane, click the **Add Token-Decrypting Certificate** link.
4. In the **Browse for Certificate file** dialog box, navigate to the certificate file that you want to add, select the certificate file, and then click **Open**.

## Additional references

[Checklist: Setting Up a Federation Server](checklist--setting-up-a-federation-server)

[Certificate Requirements for Federation Servers](../design/certificate-requirements-for-federation-servers)