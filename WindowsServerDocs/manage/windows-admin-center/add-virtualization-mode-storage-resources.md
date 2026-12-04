---
layout: Conceptual
title: Add Storage Resources to Windows Admin Center | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/add-virtualization-mode-storage-resources
breadcrumb_path: /windows-server/breadcrumbs/toc.json
uhfHeaderId: MSDocsHeader-WindowsServer
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: windows-admin-center
ms.update-cycle: 365-days
feedback_product_url: https://aka.ms/wacfeedback
description: Add storage resources in Windows Admin Center Virtualization Mode, including Windows Server clusters and non-Windows NAS or SAN systems.
author: robinharwood
ms.author: roharwoo
ms.topic: how-to
ms.date: 2026-10-14T00:00:00.0000000Z
ai-usage: ai-assisted
locale: en-us
document_id: 61b55f05-2986-72da-86c3-c39c774ec4b1
document_version_independent_id: 61b55f05-2986-72da-86c3-c39c774ec4b1
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/manage/windows-admin-center/add-virtualization-mode-storage-resources.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
page_type: conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: manage/windows-admin-center/add-virtualization-mode-storage-resources
moniker_range_name: 
monikers: []
item_type: Content
source_path: WindowsServerDocs/manage/windows-admin-center/add-virtualization-mode-storage-resources.md
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/bcbcbad5-4208-4783-8035-8481272c98b8
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/fc3f72c2-fb6f-4cea-95ee-b444e52254ee
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/68e4b2d8-b70c-4019-b49a-d1f8881e2aea
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/43b2e5aa-8a6d-4de2-a252-692232e5edc8
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/f12cf087-582d-48ac-a085-0c19adf1e391
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/67b2ba1a-6f74-4044-a48a-f0f8ad076b8f
platformId: c17505b3-94e6-efd2-31bf-52b7c73bc78d
---

# Add Storage Resources to Windows Admin Center | Microsoft Learn

Windows Admin Center Virtualization Mode can manage storage from a Windows Server storage cluster or a non-Windows network-attached storage (NAS) or storage area network (SAN) system. Add these resources when you want to make their storage available to compute hosts through Virtualization Mode.

Use the **Storage** host profile to onboard either type of storage. For a Windows Server cluster, discover existing Scale-Out File Server roles and shares or create them during onboarding.

## Prerequisites

- Complete [Install Windows Admin Center Virtualization Mode](deploy/install).
- An existing resource group. For creation steps and naming rules, see [Create a resource group](add-virtualization-mode-resources#create-a-resource-group).
- An account with the **Fabric Manager** role in Virtualization Mode.
- For Windows storage, a supported Windows Server failover cluster with:
    - DNS resolution for the cluster and every member node.
    - At least one online IPv4 cluster address.
    - SMB and WinRM connectivity from the Virtualization Mode gateway.
    - Membership in the local **Administrators** group on every cluster node.
- For existing Scale-Out File Server shares, CSV-backed paths that are available to the storage cluster.
- A resource that no other Virtualization Mode instance manages.

Important

A standalone Windows file server can't use the **Storage** host profile. Onboard its failover cluster instead. Don't mix Windows and non-Windows storage resources in one workflow.

## Add a Windows Server storage cluster

Onboard an existing Windows Server failover cluster to discover or create Scale-Out File Server roles and SMB shares.

1. In the resource pane, select the **ellipsis (...)** next to the resource group, and then select **Add resource**.
2. On the **Getting started** tab, complete the following actions:

    1. Select **Storage** for **Host profile**.
    2. Enter the cluster fully qualified domain name (FQDN), and then select **Validate**.

        Validation discovers every cluster node, verifies the supported Windows Server configuration, checks DNS and SMB connectivity, confirms that you're an administrator on every node, and checks for an existing Virtualization Mode agent.
    3. After validation succeeds, select **Add**.
    4. Select **Next**.
3. On the **Clustering** tab, select **Next**.
4. On the **Networking** tab, complete the following actions:

    1. Verify that a healthy Management intent exists or configure one.

        For Ethernet-based SMB storage, use a Storage intent. Existing intents must have a successful status and be symmetric across the cluster nodes.
    2. Select **Next**.
5. On the **Storage** tab, complete the following actions:

    1. Review the discovered **Scale-Out File Servers** and **Shares**.
    2. If you want to onboard only the existing storage configuration, continue without adding a file server or share.
    3. If you want to create a Scale-Out File Server role, complete the following actions:

        1. Select **Add file server**, and then enter a unique file-server name.
        2. Add at least one share for each new file server, and then enter:

            - A unique SMB share name.
            - A CSV-backed path for the share.

            When you submit the deployment, the workflow installs the File Server feature when needed, creates the Scale-Out File Server role and SMB shares, and registers them in Virtualization Mode.
    4. If you change Scale-Out File Server roles or shares directly on the cluster, select **Refresh**.
    5. Select **Next**.
6. On the **Compute** tab, complete the following actions:

    For storage-cluster nodes, the **Compute** tab exposes only the setting that also applies to storage resources. **Remove non-essential features** removes payloads for unused Windows Server features from storage-cluster nodes.

    1. If you want to remove payloads for unused Windows Server features, select **Remove non-essential features**.
    2. Select **Next**.
7. On the **Review** tab, complete the following actions:

    1. Verify the cluster, networking, and storage configuration.
    2. Select **Submit**.
8. Open **Workflow status** to monitor agent deployment, feature installation, storage discovery, and optional Scale-Out File Server provisioning.

    If installation or updates require a restart, Virtualization Mode drains and restarts affected cluster nodes sequentially.

    If an interrupted workflow offers **Resume**, select it to continue.

    If a failed workflow offers **Retry**, select it to rerun the failed step. Retry is limited to three attempts.

## Register non-Windows storage

Register a non-Windows NAS or SAN system as a standalone resource that uses the **Storage** host profile.

1. In the resource pane, select the **ellipsis (...)** next to the resource group, and then select **Add resource**.
2. On the **Getting started** tab, select **Storage** for **Host profile**.
3. Enter the resolvable host name or IP address of the storage system, and then select **Validate**.
4. After validation succeeds, select **Add**.
5. Continue through the wizard to the **Review** tab.
6. Verify the configuration, and then select **Submit**.

Virtualization Mode registers non-Windows storage without installing the Windows agent. Automatic SMB permission and constrained-delegation configuration aren't available for non-Windows storage.

## Remove a storage resource

Remove a storage resource when you no longer want Virtualization Mode to manage it.

1. In the resource pane, select the ellipsis (**...**) next to the resource.
2. Select **Remove resource** for a standalone non-Windows resource or **Remove cluster** for a Windows Server storage cluster.
3. Select **Remove** to confirm.
4. Monitor the removal from **Workflow status**.

For Windows storage, removal uninstalls the Virtualization Mode agents, removes their certificates and deployment files, and unregisters the storage cluster. Removing the resource from Virtualization Mode doesn't delete its Scale-Out File Server roles, shares, or stored data.