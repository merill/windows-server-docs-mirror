---
title: Checklist - Implementing a Web SSO Design | Microsoft Learn
description: 'Learn more about: Checklist: Implementing a Web SSO Design'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/deployment/checklist--implementing-a-web-sso-design
platformId: 014a5b87-8429-7d90-37fe-5316fa98002f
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
ms.topic: checklist
document_id: b6c42bbe-cdb6-8778-3a0d-9491b26ad06e
document_version_independent_id: 427951a8-b321-2522-fe3c-3753ff677b5c
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/deployment/Checklist--Implementing-a-Web-SSO-Design.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/deployment/checklist--implementing-a-web-sso-design
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/deployment/Checklist--Implementing-a-Web-SSO-Design.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/deployment/Checklist--Implementing-a-Web-SSO-Design.md
---

# Checklist - Implementing a Web SSO Design

This parent checklist includes cross-reference links to important concepts about the Web Single-Sign-On (SSO) design for Active Directory Federation Services (AD FS). It also contains links to subordinate checklists that will help you complete the tasks that are required to implement this design.

Note

Complete the tasks in this checklist in order. When a reference link takes you to a conceptual topic or to a subordinate checklist, return to this topic after you review the conceptual topic or complete the tasks in the subordinate checklist so that you can proceed with the remaining tasks in this checklist.

![Icon for the Implementing a Web SSO Design check list.](media/2b05dce3-938f-4168-9b8f-1f4398cbdb9b.gif)**Checklist: Implementing a Web SSO Design**

| Task | Reference |
| --- | --- |
| Review important concepts about the Web SSO design and determine which AD FS deployment goals you can use to customize this design to meet the needs of your organization. **Note:** | ![Icon for the Identifying Your AD FS Deployment Goals link you can use in reference to implementing a Web SSO design.](media/faa393df-4856-4431-9eda-4f4e5be72a90.gif)[Web SSO Design](/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/dd807033%28v=ws.11%29)<br>![Icon for the Web SSO Design link you can use in reference to implementing a Web SSO design.](media/faa393df-4856-4431-9eda-4f4e5be72a90.gif)[Identifying Your AD FS Deployment Goals](../design/identifying-your-ad-fs-deployment-goals) |
| Review the hardware, software, certificate, Domain Name System (DNS), attribute store, and client requirements for deploying AD FS in your organization. | ![Icon for the Appendix A: Reviewing AD FS Requirements link you can use in reference to implementing a Web SSO design.](media/faa393df-4856-4431-9eda-4f4e5be72a90.gif)[Appendix A: Reviewing AD FS Requirements](/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/ff678034%28v=ws.11%29) |
| According to your design plan, install one or more federation servers in the corporate network or in the perimeter network. **Note:** The Web SSO design requires only one federation server to function successfully. A single federation server acts in both the claims provider role and the relying party role. | ![Icon for the Checklist: Setting Up a Federation Server link you can use in reference to implementing a Web SSO design.](media/bc6cea1a-1c6c-4124-8c8f-1df5adfe8c88.gif)[Checklist: Setting Up a Federation Server](checklist--setting-up-a-federation-server) |
| (Optional) Determine whether or not your organization needs a federation server proxy in the perimeter network. | ![Icon for the Checklist: Setting Up a Federation Server Proxy link you can use in reference to implementing a Web SSO design.](media/bc6cea1a-1c6c-4124-8c8f-1df5adfe8c88.gif)[Checklist: Setting Up a Federation Server Proxy](checklist--setting-up-a-federation-server-proxy) |
| Depending on your Web SSO design plan and how you intend to use it, add the appropriate attribute store, relying party trusts, claims, and claim rules to the Federation Service. | ![Icon for the Checklist: Configuring the Account Partner Organization link you can use in reference to implementing a Web SSO design.](media/bc6cea1a-1c6c-4124-8c8f-1df5adfe8c88.gif)[Checklist: Configuring the Account Partner Organization](checklist--configuring-the-account-partner-organization) |
| If you are an administrator in the resource partner organization, claims-enable your Web browser application, Web service application, or Microsoft® Office SharePoint® Server application using WIF and the WIF SDK. **Note:** | ![Icon for the Windows Identity Foundation link you can use in reference to implementing a Web SSO design.](media/faa393df-4856-4431-9eda-4f4e5be72a90.gif)[Windows Identity Foundation](/en-us/previous-versions/troubleshoot/dotnet/framework/windows-identity-foundation)<br>![web sso](media/faa393df-4856-4431-9eda-4f4e5be72a90.gif)[Windows Identity Foundation SDK](/en-us/previous-versions/troubleshoot/dotnet/framework/windows-identity-foundation) |