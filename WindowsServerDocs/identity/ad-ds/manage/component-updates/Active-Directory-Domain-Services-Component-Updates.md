---
title: Active Directory Domain Services Component Updates | Microsoft Learn
description: This document discusses the AD DS component updates for Windows Server 2012 R2
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/component-updates/active-directory-domain-services-component-updates
platformId: 3fd928de-37d7-e454-e479-ae021cd01187
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: ad-ds
ms.update-cycle: 1095-days
author: robinharwood
ms.author: roharwoo
ms.date: 2025-05-12T00:00:00Z
ms.topic: overview
document_id: dbe0864a-ad3b-d4f9-0b13-53e8b340928c
document_version_independent_id: ba5392a5-1c17-9b32-67fc-3a3839d5d381
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-ds/manage/component-updates/Active-Directory-Domain-Services-Component-Updates.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-ds/manage/component-updates/active-directory-domain-services-component-updates
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-ds/manage/component-updates/Active-Directory-Domain-Services-Component-Updates.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-ds/manage/component-updates/Active-Directory-Domain-Services-Component-Updates.md
---

# Active Directory Domain Services Component Updates

This module introduces the components that received minor updates in the Directory Services and Identity spaces.

| About the Author |
| --- |
| **Author:** |
| **Bio:** |
| **Contributors** |
| **Reviewers** |

Note

This content is written by a Microsoft customer support engineer, and is intended for experienced administrators and systems architects who are looking for deeper technical explanations of features and solutions in Windows Server 2012 R2 than topics on TechNet usually provide. However, it has not undergone the same editing passes, so some of the language may seem less polished than what is typically found on TechNet.

### What You Will Learn

After completing this module, you will be able to:

- Explain the component updates made within the Directory Services and Identity technology areas in Windows Server 2012 R2

    - [SPN and UPN uniqueness](spn-and-upn-uniqueness)
    - [Winlogon Automatic Restart Sign-On (ARSO)](winlogon-automatic-restart-sign-on--arso-)
    - [TPM Key Attestation](tpm-key-attestation)
    - [CA Backup and Restore Windows PowerShell cmdlets](ca-backup-and-restore-windows-powershell-cmdlets)
    - [Command line process auditing](command-line-process-auditing)
    - [Credentials Protection and Management](/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/dn408190%28v=ws.11%29)
    - [Directory Services component updates](directory-services-component-updates)

        - [Domain and Forest Functional Levels](directory-services-component-updates#BKMK_FL)
        - [Deprecation of NTFRS](directory-services-component-updates#BKMK_NTFRS)
        - [LDAP Query Optimizer changes](directory-services-component-updates#BKMK_LDAPQuery)
        - [1644 Event improvements](directory-services-component-updates#BKMK_1644)
        - [Active Directory Replication throughput improvement](directory-services-component-updates#BKMK_ADRepl)