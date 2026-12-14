---
title: Install a policy module with the Network Device Enrollment Service in Windows Server | Microsoft Learn
description: Learn how to install, configure, and uninstall a policy module with the Network Device Enrollment Service.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/install-policy-module-network-device-enrollment-service
platformId: 096bdd89-f1fe-7015-13c4-6db668c77ff0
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
ms.topic: how-to
ms.author: roharwoo
ms.date: 2025-03-27T00:00:00Z
document_id: dda2915d-7e73-dbee-72fb-832c36a859d6
document_version_independent_id: dda2915d-7e73-dbee-72fb-832c36a859d6
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-cs/install-policy-module-network-device-enrollment-service.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-cs/install-policy-module-network-device-enrollment-service
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-cs/install-policy-module-network-device-enrollment-service.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-cs/install-policy-module-network-device-enrollment-service.md
---

# Install a policy module with the Network Device Enrollment Service in Windows Server

[Network Device Enrollment Service(NDES) for Active Directory Certificate Services](/en-us/windows-server/identity/ad-cs/network-device-enrollment-service-overview) support a policy module that provides extra security for the Simple Certificate Enrollment Protocol (SCEP). Using a policy module the NDES requires extra authentication to ensure that the certificate is issued to the right user.

This article covers how-to install and configure a policy module with the Network Device Enrollment Service (NDES).

## Prerequisites

- NDES role service is installed
- NDES is configured
- Read [Use a policy module with Network Device Enrollment Service](/en-us/windows-server/identity/ad-cs/use-policy-module-with-network-device-enrollment-service)

## How to install and uninstall the policy module

Before you can install the policy module, you must first install and configure NDES, and verify that the service communicate successfully with an issuing certification authority.

If you have a software solution that includes the policy module, follow the installation and configuration instructions for the software rather than the instructions in this section. For example, Configuration Manager provides its own wizard, and the Configuration Manager Policy Module Setup wizard, to install and configure the policy module.

If there are no accompanying instructions, or you developed your own policy module, use the following steps.

### Install and configure the policy module

1. Copy the .dll file for the policy module onto the server that runs the NDES.
2. Register the policy module by using the Regsvr32.exe command from an elevated command prompt.

    For example, if your policy module is named ndespol.dll, type **Regsvr32 ndespol.dll** and press ENTER.
3. Run the following Windows PowerShell cmdlets to update the registry path HKEY\_LOCAL\_MACHINE\SOFTWARE\Microsoft\Cryptography\MSCEP:

    ```powershell
    Invoke-Item -Path HKLM:\SOFTWARE\Microsoft\Cryptography\MSCEP\Modules
    ```

    This command creates the new \Modules key.

    ```powershell
    New-ItemProperty HKLM:\SOFTWARE\Microsoft\Cryptography\MSCEP\Modules\ -Name Policy -PropertyType String -Value "NDESPolicy.OTA.1"
    ```

    This command specifies the policy module name, using **NDESPolicy.OTA.1** as an example. Replace **NDESPolicy.OTA.1** with the name of your own policy module.
4. Restart Internet Information Services (IIS) by typing **IISReset** from an elevated command prompt.

NDES supports only one registered policy module. After you register it, it's always used with NDES. To remove the policy module, manually uninstall it by updating the registry and unregistering the policy module.

Important

Removing the NDES role service doesn't uninstall the policy module.

### Uninstall the policy module

1. Run the following Windows PowerShell cmdlet to remove the registry settings:

    ```powershell
    Remove-Item -Path HKLM:\SOFTWARE\Microsoft\Cryptography\MSCEP\Modules -Recurse
    ```
2. From an elevated command prompt, run the regsvr32.exe command with the /u option to unregister the policy module.

    For example, if the policy module name is ndespol.dll, type **regsvr32 ndespol.dll /u** and press ENTER.