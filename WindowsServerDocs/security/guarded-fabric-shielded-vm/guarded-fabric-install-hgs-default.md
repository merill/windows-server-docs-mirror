---
title: Install HGS in a new forest | Microsoft Learn
description: 'Learn more about: Install HGS in a new forest'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/security/guarded-fabric-shielded-vm/guarded-fabric-install-hgs-default
platformId: c7e78352-e3d2-ac3e-be08-70f65db0565f
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: security
ms.update-cycle: 1095-days
ms.topic: install-set-up-deploy
author: robinharwood
ms.author: roharwoo
ms.date: 2018-08-29T00:00:00Z
document_id: 38885446-11b4-8ca4-42bd-010101e22b18
document_version_independent_id: d097f226-a5f5-ce08-1dba-4a18143ef320
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/security/guarded-fabric-shielded-vm/guarded-fabric-install-hgs-default.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: security/guarded-fabric-shielded-vm/guarded-fabric-install-hgs-default
moniker_range_name: ''
source_path: WindowsServerDocs/security/guarded-fabric-shielded-vm/guarded-fabric-install-hgs-default.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/security/guarded-fabric-shielded-vm/guarded-fabric-install-hgs-default.md
---

# Install HGS in a new forest

## Add the HGS server role

Run the following commands in an elevated PowerShell session to add the HGS server role and install HGS.

Add the Host Guardian Service role by running the following command:

```powershell
Install-WindowsFeature -Name HostGuardianServiceRole -IncludeManagementTools -Restart
```

## Install HGS

The Host Guardian Service should be installed in a separate Active Directory forest. Ensure that the HGS machine is **not** joined to a domain before you start and sign in as the local machine Administrtor.

Run the following commands to install the Host Guardian Service and configure its domain. The password you specify here will only apply to the Directory Services Repair Mode password for Active Directory; it will *not* change your admin account's login password. You may provide any domain name of your choosing for -HgsDomainName.

```powershell
$adminPassword = Read-Host -Prompt 'Enter the Directory Services Restore Mode password' -AsSecureString

Install-HgsServer -HgsDomainName 'bastion.local' -SafeModeAdministratorPassword $adminPassword -Restart
```