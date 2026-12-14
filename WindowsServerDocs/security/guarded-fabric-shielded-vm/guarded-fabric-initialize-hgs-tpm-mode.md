---
title: Initialize HGS using TPM-trusted attestation | Microsoft Learn
description: 'Learn more about: Initialize HGS using TPM-trusted attestation'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/security/guarded-fabric-shielded-vm/guarded-fabric-initialize-hgs-tpm-mode
platformId: 8cb48975-09ab-0a35-a4fa-35af94c4ce90
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: security
ms.update-cycle: 1095-days
ms.topic: how-to
author: robinharwood
ms.author: roharwoo
ms.date: 2018-08-29T00:00:00Z
document_id: 909f6d4d-73a9-0687-2d23-0f9a8b76578f
document_version_independent_id: 1a85b952-fd41-7c74-fde2-c13db29726c6
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/security/guarded-fabric-shielded-vm/guarded-fabric-initialize-hgs-tpm-mode.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: security/guarded-fabric-shielded-vm/guarded-fabric-initialize-hgs-tpm-mode
moniker_range_name: ''
source_path: WindowsServerDocs/security/guarded-fabric-shielded-vm/guarded-fabric-initialize-hgs-tpm-mode.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/security/guarded-fabric-shielded-vm/guarded-fabric-initialize-hgs-tpm-mode.md
---

# Initialize HGS using TPM-trusted attestation

These steps vary depending on whether you are initializing HGS in a new forest or an existing bastion forest:

1. [Initialize the HGS cluster in a new forest (default)](guarded-fabric-initialize-hgs-tpm-mode-default)

    -Or-

    [Initialize the HGS cluster in an existing bastion forest](guarded-fabric-initialize-hgs-tpm-mode-bastion)
2. [Install trusted TPM root certificates](guarded-fabric-install-trusted-tpm-root-certificates)
3. [Configure the fabric DNS](guarded-fabric-configuring-fabric-dns)