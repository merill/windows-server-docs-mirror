---
title: Create a Rule to Send Claims Using a Custom Rule | Microsoft Learn
description: 'Learn more about: Create a Rule to Send Claims Using a Custom Rule'
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/operations/create-a-rule-to-send-claims-using-a-custom-rule
platformId: 313f6de6-26e8-e1ca-8f70-725b0725b174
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
ai-usage: ai-assisted
document_id: c7af208e-5cab-271a-05bb-752a5372e9ae
document_version_independent_id: e6eb887b-1962-7d10-d2e6-fa5d5f2b1373
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/operations/Create-a-Rule-to-Send-Claims-Using-a-Custom-Rule.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/operations/create-a-rule-to-send-claims-using-a-custom-rule
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/operations/Create-a-Rule-to-Send-Claims-Using-a-Custom-Rule.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/operations/Create-a-Rule-to-Send-Claims-Using-a-Custom-Rule.md
---

# Create a Rule to Send Claims Using a Custom Rule

By using the **Send Claims Using a Custom Rule** template in Active Directory Federation Services (AD FS), you can create custom claim rules for situation in which a standard rule template does not satisfy the requirements of your organization. Custom claim rules are written in the claim rule language and must then be copied into the **Custom rule** text box before they can be used in a rule set. For information about constructing the syntax for an advanced rule, see [The Role of the Claim Rule Language](../technical-reference/the-role-of-the-claim-rule-language).

You can use the following procedure to create a claim rule by using the AD FS Management snap-in.

Membership in **Administrators**, or equivalent, on the local computer is the minimum requirement to complete this procedure. Review details about using the appropriate accounts and group memberships at [Local and Domain Default Groups](/en-us/previous-versions/orphan-topics/ws.10/dd728026%28v=ws.10%29).

## To create a rule to pass through or filter an incoming claim on a Relying Party Trust in Windows Server 2016

1. In Server Manager, select **Tools**, and then select **AD FS Management**.
2. In the console tree, under **AD FS**, select **Relying Party Trusts**. ![Screenshot of AD FS Management with Relying Party Trusts highlighted in the console tree.](media/create-a-rule-to-pass-through-or-filter-an-incoming-claim/claimrule9.png)
3. Open the shortcut menu for the selected trust, and then select **Edit Claim Issuance Policy**. ![Screenshot of AD FS Management with Edit Claim Issuance Policy highlighted for the selected relying party trust.](media/create-a-rule-to-pass-through-or-filter-an-incoming-claim/claimrule10.png)
4. In the **Edit Claim Issuance Policy** dialog box, under **Issuance Transform Rules** select **Add Rule** to start the rule wizard. ![Screenshot of the Edit Claim Issuance Policy dialog box with the Add Rule button available.](media/create-a-rule-to-pass-through-or-filter-an-incoming-claim/claimrule11.png)
5. On the **Select Rule Template** page, under **Claim rule template**, select **Send Claims Using a Custom Rule** from the list, and then select **Next**. ![Screenshot of the AD FS Select Rule Template page for a Windows Server 2016 relying party trust with Send Claims Using a Custom Rule selected.](media/create-a-rule-to-send-claims-using-a-custom-rule/custom3.png)
6. On the **Configure Rule** page, under **Claim rule name**, type the display name for this rule. Under **Custom rule**, type or paste the claim rule language syntax that you want for this rule. ![Screenshot of the AD FS Configure Rule page for a Windows Server 2016 relying party trust with empty Claim rule name and Custom rule fields.](media/create-a-rule-to-send-claims-using-a-custom-rule/custom4.png)
7. Select **Finish**.
8. In the **Edit Claim Rules** dialog box, select **OK** to save the rule.

## To create a rule to pass through or filter an incoming claim on a Claims Provider Trust in Windows Server 2016

1. In Server Manager, select **Tools**, and then select **AD FS Management**.
2. In the console tree, under **AD FS**, select **Claims Provider Trusts**. ![Screenshot of AD FS Management with Claims Provider Trusts highlighted in the console tree.](media/create-a-rule-to-pass-through-or-filter-an-incoming-claim/claimrule1.png)
3. Open the shortcut menu for the selected trust, and then select **Edit Claim Rules**. ![Screenshot of AD FS Management with Edit Claim Rules highlighted for the selected claims provider trust.](media/create-a-rule-to-pass-through-or-filter-an-incoming-claim/claimrule2.png)
4. In the **Edit Claim Rules** dialog box, under **Acceptance Transform Rules** select **Add Rule** to start the rule wizard. ![Screenshot of the Edit Claim Rules dialog box with the Add Rule button highlighted on the Acceptance Transform Rules tab.](media/create-a-rule-to-pass-through-or-filter-an-incoming-claim/claimrule3.png)
5. On the **Select Rule Template** page, under **Claim rule template**, select **Send Claims Using a Custom Rule** from the list, and then select **Next**. ![Screenshot of the AD FS Select Rule Template page for a Windows Server 2016 claims provider trust with Send Claims Using a Custom Rule selected.](media/create-a-rule-to-send-claims-using-a-custom-rule/custom3.png)
6. On the **Configure Rule** page, under **Claim rule name**, type the display name for this rule. Under **Custom rule**, type or paste the claim rule language syntax that you want for this rule. ![Screenshot of the AD FS Configure Rule page for a Windows Server 2016 claims provider trust with empty Claim rule name and Custom rule fields.](media/create-a-rule-to-send-claims-using-a-custom-rule/custom4.png)
7. Select **Finish**.
8. In the **Edit Claim Rules** dialog box, select **OK** to save the rule.

## To create a rule to send claims by using a custom claim in Windows Server 2012 R2

1. In Server Manager, select **Tools**, and then select **AD FS Management**.
2. In the console tree, under **AD FS\Trust Relationships**, select either **Claims Provider Trusts** or **Relying Party Trusts**, and then, in the list, select the trust for which you want to create the rule.
3. Open the shortcut menu for the selected trust, and then select **Edit Claim Rules**. ![Screenshot of AD FS Management in Windows Server 2012 R2 with Edit Claim Rules highlighted for the selected relying party trust.](media/create-a-rule-to-pass-through-or-filter-an-incoming-claim/claimrule6.png)
4. In the **Edit Claim Rules** dialog box, select one of the following tabs based on the trust you're editing and the rule set where you want to create the rule, and then select **Add Rule** to start the wizard for that rule set:

    - **Acceptance Transform Rules**
    - **Issuance Transform Rules**
    - **Issuance Authorization Rules**
    - **Delegation Authorization Rules**![Screenshot of the Edit Claim Rules dialog box with the Issuance Authorization Rules tab selected and the Add Rule button available.](media/create-a-rule-to-permit-all-users/permitall5.png)
5. On the **Select Rule Template** page, under **Claim rule template**, select **Send Claims Using a Custom Rule** from the list, and then select **Next**. ![Screenshot of the AD FS Select Rule Template page for a Windows Server 2012 R2 trust with Send Claims Using a Custom Rule selected.](media/create-a-rule-to-send-claims-using-a-custom-rule/custom1.png)
6. On the **Configure Rule** page, under **Claim rule name**, type the display name for this rule. Under **Custom rule**, type or paste the claim rule language syntax that you want for this rule. ![Screenshot of the AD FS Configure Rule page for a Windows Server 2012 R2 trust with empty Claim rule name and Custom rule fields.](media/create-a-rule-to-send-claims-using-a-custom-rule/custom2.png)
7. Select **Finish**.
8. In the **Edit Claim Rules** dialog box, select **OK** to save the rule.

## Additional references

[Configure Claim Rules](configure-claim-rules)

[Checklist: Creating Claim Rules for a Relying Party Trust](/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/ee913578%28v=ws.11%29)

[Checklist: Creating Claim Rules for a Claims Provider Trust](/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/ee913564%28v=ws.11%29)

[When to Use an Authorization Claim Rule](../technical-reference/when-to-use-an-authorization-claim-rule)

[The Role of Claims](../technical-reference/the-role-of-claims)

[The Role of Claim Rules](../technical-reference/the-role-of-claim-rules)