---
title: Scenario Implement Retention of Information on File Servers | Microsoft Learn
description: 'Learn more about: Scenario: Implement Retention of Information on File Servers'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/solution-guides/scenario--implement-retention-of-information-on-file-servers
platformId: f0f52766-5156-62e4-417c-c8a5e54abf28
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
ms.date: 2022-04-01T00:00:00Z
ms.topic: solution-overview
document_id: b1fa042f-0954-baa9-7344-d6d53db5c035
document_version_independent_id: 2abf0802-16c8-a10a-dc01-3d3bf8086367
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/solution-guides/Scenario--Implement-Retention-of-Information-on-File-Servers.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/solution-guides/scenario--implement-retention-of-information-on-file-servers
moniker_range_name: ''
source_path: WindowsServerDocs/identity/solution-guides/Scenario--Implement-Retention-of-Information-on-File-Servers.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/solution-guides/Scenario--Implement-Retention-of-Information-on-File-Servers.md
---

# Scenario Implement Retention of Information on File Servers

A retention period is the amount of time that a document should be kept before it's expired. Depending on the organization, the retention period can be different. You can classify files in a folder as having a short, medium, or long-term retention period, and then assign a time frame for each period. You may want to keep a file indefinitely by putting it on legal hold.

## Scenario description

File Classification Infrastructure and File Server Resource Manager uses file management tasks and file classification to apply retention periods for a set of files. You can assign a retention period on a folder and then use a file management task to configure how long an assigned retention period is to last. When the files in the folder are about to expire, the owner of the file receives a notification email. You can also classify a file as being on legal hold so that the file management task won't expire the file.

You can find planning information for configuring retention in [Plan for Retention of Information on File Servers](plan-retention-information-file-servers).

You can find steps for classifying files for legal hold and configuring a retention period in [Deploy Implementing Retention of Information on File Servers (Demonstration Steps)](deploy-implementing-retention-of-information-on-file-servers--demonstration-steps-).

Note

That scenario only discusses how to manually classify a document for legal hold. However, it is possible to automatically classify documents for legal hold. One way to do this is to create a Windows PowerShell classifier that compares the file owner to a list of user accounts that are under legal hold. If the file owner is a part of the user account list, the file is classified for legal hold.

## In this scenario

This scenario is part of the Dynamic Access Control scenario. For more information about Dynamic Access Control, see:

- [Dynamic Access Control: Scenario Overview](dynamic-access-control--scenario-overview)