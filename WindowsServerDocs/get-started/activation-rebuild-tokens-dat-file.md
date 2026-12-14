---
title: Rebuild the Windows Activation Tokens Dat File | Microsoft Learn
description: Learn how to resolve a generic Windows activation failure by rebuilding the Tokens.dat file and reinstalling the Windows product key.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/get-started/activation-rebuild-tokens-dat-file
platformId: c99af18d-0c9d-a7d6-b909-4b25487ec00e
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: getting-started
ms.update-cycle: 365-days
ms.topic: troubleshooting-problem-resolution
ms.date: 2021-06-22T00:00:00Z
author: robinharwood
ms.author: roharwoo
ai-usage: ai-assisted
document_id: 07bdf421-565b-5e12-141c-c80b9858df37
document_version_independent_id: 8bad2676-c778-b9e0-bfbd-e8698bbc3c10
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/get-started/activation-rebuild-tokens-dat-file.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: get-started/activation-rebuild-tokens-dat-file
moniker_range_name: ''
source_path: WindowsServerDocs/get-started/activation-rebuild-tokens-dat-file.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/get-started/activation-rebuild-tokens-dat-file.md
---

# Rebuild the Windows Activation Tokens Dat File

The Tokens.dat file stores data that Windows uses for activation. If Windows activation fails without a specific error that directs you to another solution, rebuilding this file and reinstalling the product key can resolve the failure.

You'll rebuild Tokens.dat and reinstall the product key.

## Prerequisites

- An account that's a member of the local Administrators group.
- The correct product key for the installed Windows edition and activation method. For a Key Management Services (KMS) client, see [KMS client activation and product keys](kms-client-activation-keys).

## Symptoms

Windows activation fails, and no specific error code identifies the failure.

## Cause

A generic activation failure doesn't identify a single verified cause. Use this solution when your troubleshooting indicates that you should rebuild the Windows activation token data in the Tokens.dat file.

## Solution

To rebuild the Tokens.dat file and reinstall the product key, sign in with an account that's a member of the local Administrators group, have the correct product key available, and follow these steps:

1. Open an elevated Command Prompt window:

    **For Windows 10**

    1. Open the **Start** menu, and enter **cmd**.
    2. In the search results, select and hold (or right-click) **Command Prompt**, and then select **Run as administrator**.

    **For Windows 8.1**

    1. Swipe in from the right edge of the screen, and then tap **Search**. Or, if you're using a mouse, point to the lower-right corner of the screen, and then select **Search**.
    2. In the search box, enter **cmd**.
    3. Select and hold (or right-click) the **Command Prompt** icon.
    4. Select **Run as administrator**.

    **For Windows 7**

    1. Open the **Start** menu, and enter **cmd**.
    2. In the search results, select and hold (or right-click) **cmd.exe**, and then select **Run as administrator**.
2. Enter the commands that apply to your operating system.

    For Windows 10, Windows 11, Windows Server 2016, and later versions of Windows Server, enter the following commands in sequence:

    ```cmd
    net stop sppsvc
    cd %Systemdrive%\Windows\System32\spp\store\2.0\
    ren tokens.dat tokens.bar
    net start sppsvc
    cscript.exe %windir%\system32\slmgr.vbs /rilc
    ```

    For Windows 8.1, Windows Server 2012, and Windows Server 2012 R2, enter the following commands in sequence:

    ```cmd
    net stop sppsvc
    cd %Systemdrive%\Windows\System32\spp\store\
    ren tokens.dat tokens.bar
    net start sppsvc
    cscript.exe %windir%\system32\slmgr.vbs /rilc
    ```

    For Windows 7, Windows Server 2008, and Windows Server 2008 R2, enter the following commands in sequence:

    ```cmd
    net stop sppsvc
    cd %Systemdrive%\Windows\ServiceProfiles\NetworkService\AppData\Roaming\Microsoft\SoftwareProtectionPlatform
    ren tokens.dat tokens.bar
    net start sppsvc
    cscript.exe %windir%\system32\slmgr.vbs /rilc
    ```
3. Restart the computer.
4. Reinstall the product key by using one of the following methods:

    - At an elevated Command Prompt, enter the following command. Replace `<Product key>` with your product key, without the angle brackets.

        ```cmd
        cscript.exe %windir%\system32\slmgr.vbs /ipk <Product key>
        ```

        Important

        Don't use the `/upk` switch to uninstall a product key. To replace an existing product key, use the `/ipk` switch.
    - Select and hold (or right-click) **My Computer**, select **Properties**, and then select **Change product key**.

## If rebuilding Tokens.dat doesn't resolve Windows activation

If activation still fails, see [Troubleshooting Windows volume activation](activation-troubleshooting-guide). If you can't resolve the issue, [contact Microsoft Support](https://support.microsoft.com/home/contact?linkquery=Activate%20windows).