---
title: Active Directory Forest Recovery - Identify the problem | Microsoft Learn
description: When symptoms of a forest-wide failure appear, such as in event logs or other monitoring solutions, work with Microsoft Support to determine the cause of the failure and evaluate any possible remedies.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-identify-the-problem
platformId: cd7d0bd9-ed95-7fe1-ebbc-b1bb3a8b0692
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: ad-ds
ms.update-cycle: 1095-days
ms.author: roharwoo
author: robinharwood
ms.date: 2023-06-10T00:00:00Z
ms.topic: troubleshooting
document_id: 663e46ac-f70f-38fc-6d9b-04d613a9305d
document_version_independent_id: 663e46ac-f70f-38fc-6d9b-04d613a9305d
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-identify-the-problem.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-identify-the-problem
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-identify-the-problem.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-identify-the-problem.md
---

# Active Directory Forest Recovery - Identify the problem

When symptoms of a forest-wide failure appear, such as in event logs or other monitoring solutions, work with Microsoft Support to determine the cause of the failure and evaluate any possible remedies.

Important

This guide doesn't cover security recommendations for how to recover a forest that has been hacked or compromised. In general, it's recommended to follow [Best Practices for Securing Active Directory](/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory) and Pass-the-Hash mitigation techniques to harden the environment. For more information, see [Mitigating Pass-the-Hash (PtH) Attacks and Other Credential Theft Techniques](https://www.microsoft.com/download/details.aspx?id=36036).

## Examples of forest-wide failures

- All DCs are logically corrupted or physically damaged to a point that business continuity is impossible; for example, all business applications that depend on AD DS aren't functional.
- A rogue administrator compromised the Active Directory environment.
- An attacker intentionally — or an administrator accidentally — runs a script that spreads data corruption across the forest.
- An attacker intentionally — or an administrator accidentally — extends the Active Directory schema with malicious or conflicting changes.
- The content, or a backup of a Domain Controller, has been exposed to an external party, but leaked credentials haven't been used to modify AD data. In this case, you may not need to restore the AD database from backup and reinstall all DCs. You may need to reset all password of users, computers, trusts and (g)MSA accounts.
- An attacker installed malicious software on DCs, and you were advised by Microsoft Support to recover the forest from backup.
- None of the DCs can replicate with their replication partners.
- Changes can't be made to AD DS at any domain controller.
- New DCs can't be installed in any domain.