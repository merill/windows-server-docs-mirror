---
title: Retrieve base & delta CRLs using Web Enrollment in AD CS | Microsoft Learn
description: Learn how to retrieve the current base and delta certificate revocation lists (CRLs) using Certification Authority Web Enrollment role service in Windows Server
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/retrieve-base-and-delta-crl
platformId: ae6f56e9-ba4c-cbdd-1598-e12e4c995689
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: security
ms.update-cycle: 1095-days
author: robinharwood
ms.author: roharwoo
ms.topic: how-to
ms.date: 2023-09-04T00:00:00Z
document_id: 9efc2e84-f5f1-eec4-03fe-ac73ed3e2e53
document_version_independent_id: 9efc2e84-f5f1-eec4-03fe-ac73ed3e2e53
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-cs/retrieve-base-and-delta-crl.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-cs/retrieve-base-and-delta-crl
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-cs/retrieve-base-and-delta-crl.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-cs/retrieve-base-and-delta-crl.md
---

# Retrieve base & delta CRLs using Web Enrollment in AD CS

This article shows you how to retrieve the current base and delta certificate revocation lists (CRLs) using the Certification Authority (CA) Web Enrollment role service. The CA Web Enrollment role service provides a set of web pages that allow interaction with the Certification Authority role service. To learn more about Certification Authority Web Enrollment, see [What is the Certification Authority Role Service?](certification-authority-role).

## Prerequisites

Before you can retrieve base and delta CRLs, your computer must meet the following requirements:

- Have a server that is a domain member with the Certificate Enrollment Web Service installed.
- Client computers must be running Windows or Windows Server.

## Retrieve a certificate revocation list by using a web browser

1. Open your web browser and connect to `https://<servername>/certsrv`, where `<servername>` is the name of the server running the CA Web Enrollment role service.
2. Select **Download a CA certificate, certificate chain, or CRL**.
3. Select the encoding method that you want to use for the CRL, **DER** or **Base 64**.
4. Select one of the following actions:

    - **Download CA certificate**.
    - **Download CA certificate chain**.
    - **Download latest base CRL**.
    - **Download latest delta CRL**.

    Note

    The latest base CRL must already be installed for the delta CRL to function.
5. When the **File Download** dialog box appears, select **Save**. Select a folder on your computer to store the `.crl` file, and then select **Save**.
6. Open Windows Explorer and locate the `.crl` file you saved.
7. Right-click the `.cer` or `.crl` file and select **Install Certificate** or **Install CRL**, and then select **Next**.
8. When the Certificate Import Wizard opens, select **Automatically select the certificate store based on the type of certificate**.