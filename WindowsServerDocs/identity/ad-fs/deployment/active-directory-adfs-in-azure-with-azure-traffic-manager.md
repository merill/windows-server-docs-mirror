---
title: High availability cross-geographic AD FS deployment in Azure with Azure Traffic Manager | Microsoft Learn
description: How to deploy AD FS in Azure for high availability.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/deployment/active-directory-adfs-in-azure-with-azure-traffic-manager
platformId: 751a3a4e-6a52-7893-7b77-ac7feb874f21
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
services: active-directory
ms.topic: how-to
ms.date: 2025-04-08T00:00:00Z
ms.custom: sfi-image-nochange
ai-usage: ai-assisted
document_id: 2427554b-3bca-1b79-c037-97bdce61e093
document_version_independent_id: 56f5a1ef-9c76-ca18-dbe4-d285bc36d967
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/identity/ad-fs/deployment/active-directory-adfs-in-azure-with-azure-traffic-manager.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity/ad-fs/deployment/active-directory-adfs-in-azure-with-azure-traffic-manager
moniker_range_name: ''
source_path: WindowsServerDocs/identity/ad-fs/deployment/active-directory-adfs-in-azure-with-azure-traffic-manager.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/identity/ad-fs/deployment/active-directory-adfs-in-azure-with-azure-traffic-manager.md
---

# High availability cross-geographic AD FS deployment in Azure with Azure Traffic Manager

[AD FS deployment in Azure](how-to-connect-fed-azure-adfs) provides step-by-step guideline as to how you can deploy a simple AD FS infrastructure for your organization in Azure. This article provides the next steps to create a cross-geographic deployment of AD FS in Azure using [Azure Traffic Manager](/en-us/azure/traffic-manager/). Azure Traffic Manager helps create a geographically spread high availability and high-performance AD FS infrastructure for your organization by making use of range of routing methods available to suit different needs from the infrastructure.

A highly available cross-geographic AD FS infrastructure enables:

- **Elimination of single point of failure:** With failover capabilities of Azure Traffic Manager, you can achieve a highly available AD FS infrastructure even when one of the data centers in a part of the globe goes down
- **Improved performance:** You can use the suggested deployment in this article to provide a high-performance AD FS infrastructure that can help users authenticate faster.

## Design principles

![Diagram of AD FS deployments in two Azure regions connected to users and the web through Traffic Manager.](media/active-directory-adfs-in-azure-with-azure-traffic-manager/blockdiagram.png)

 The diagram shows an enterprise network with a domain controller providing Domain Name System (DNS) services and internal users connected through ExpressRoute to Azure. Azure contains two virtual networks, Geo1 and Geo2. Each virtual network has an internal subnet with two domain controller and AD FS servers behind an Azure load balancer. Each virtual network also has a perimeter subnet with two Web Application Proxy (WAP) servers behind an external load balancer. Traffic Manager uses DNS responses to direct web clients to the external load balancer in either region.

The basic design principles will be same as listed in Design principles in the article AD FS deployment in Azure. The diagram above shows a simple extension of the basic deployment to another geographical region. Below are some points to consider when extending your deployment to new geographical region

- **Virtual network:** You should create a new virtual network in the geographical region you want to deploy additional AD FS infrastructure. In the diagram above you see Geo1 VNET and Geo2 VNET as the two virtual networks in each geographical region.
- **Domain controllers and AD FS servers in new geographical VNET:** It is recommended to deploy domain controllers in the new geographical region so that the AD FS servers in the new region do not have to contact a domain controller in another far away network to complete an authentication and thereby improving the performance.
- **Storage accounts:** Storage accounts are associated with a region. Since you will be deploying machines in a new geographic region, you will have to create new storage accounts to be used in the region.
- **Network Security Groups:** As storage accounts, Network Security Groups created in a region cannot be used in another geographical region. Therefore, you will need to create new network security groups similar to those in the first geographical region for INT and DMZ subnet in the new geographical region.
- **DNS Labels for public IP addresses:** Azure Traffic Manager can refer to endpoints ONLY via DNS labels. Therefore, you are required to create DNS labels for the External Load Balancers' public IP addresses.
- **Azure Traffic Manager:** Microsoft Azure Traffic Manager allows you to control the distribution of user traffic to your service endpoints running in different datacenters around the world. Azure Traffic Manager works at the DNS level. It uses DNS responses to direct end-user traffic to globally-distributed endpoints. Clients then connect to those endpoints directly. With different routing options of Performance, Weighted and Priority, you can easily choose the routing option best suited for your organization's needs.
- **V-net to V-net connectivity between two regions:** You do not need to have connectivity between the virtual networks itself. Since each virtual network has access to domain controllers and has AD FS and WAP server in itself, they can work without any connectivity between the virtual networks in different regions.

## Steps to integrate Azure Traffic Manager

### Deploy AD FS in the new geographical region

Follow the steps and guidelines in [AD FS deployment in Azure](how-to-connect-fed-azure-adfs) to deploy the same topology in the new geographical region.

### DNS labels for public IP addresses of the Internet Facing (public) Load Balancers

As mentioned above, the Azure Traffic Manager can only refer to DNS labels as endpoints and therefore it is important to create DNS labels for the External Load Balancers' public IP addresses. Below screenshot shows how you can configure your DNS label for the public IP address.

![Screenshot of an Azure public IP configuration with the DNS name label set to eastfabsts.](media/active-directory-adfs-in-azure-with-azure-traffic-manager/eastfabstsdnslabel.png)

### Deploying Azure Traffic Manager

Follow the steps below to create a traffic manager profile. For more information, you can also refer to [Manage an Azure Traffic Manager profile](/en-us/azure/traffic-manager/traffic-manager-manage-profiles).

1. **Create a Traffic Manager profile:** Give your traffic manager profile a unique name. This name of the profile is part of the DNS name and acts as a prefix for the Traffic Manager domain name label. The name / prefix is added to .trafficmanager.net to create a DNS label for your traffic manager. The screenshot below shows the traffic manager DNS prefix being set as mysts and resulting DNS label will be mysts.trafficmanager.net.

    ![Screenshot of Azure Traffic Manager profile creation with the Performance routing method selected.](media/active-directory-adfs-in-azure-with-azure-traffic-manager/trafficmanager01.png)
2. **Traffic routing method:** There are three routing options available in traffic manager:

    - Priority
    - Performance
    - Weighted

        **Performance** is the recommended option to achieve highly responsive AD FS infrastructure. However, you can choose any routing method best suited for your deployment needs. The AD FS functionality is not impacted by the routing option selected. See [Traffic Manager traffic routing methods](/en-us/azure/traffic-manager/traffic-manager-routing-methods) for more information. In the sample screenshot above you can see the **Performance** method selected.
3. **Configure endpoints:** In the traffic manager page, select **Endpoints**, and then select **Add**. This will open an Add endpoint page similar to the screenshot below

    ![Screenshot of an Azure Traffic Manager endpoint targeting the East Asia public IP address for fs.fabidentity.com.](media/active-directory-adfs-in-azure-with-azure-traffic-manager/eastfsendpoint.png)

    For the different inputs, follow the guideline below:

    **Type:** Select Azure endpoint as we will be pointing to an Azure public IP address.

    **Name:** Create a name that you want to associate with the endpoint. This is not the DNS name and has no bearing on DNS records.

    **Target resource type:** Select Public IP address as the value to this property.

    **Target resource:** This will give you an option to choose from the different DNS labels you have available under your subscription. Choose the DNS label corresponding to the endpoint you are configuring.

    Add endpoint for each geographical region you want the Azure Traffic Manager to route traffic to. For more information and detailed steps on how to add / configure endpoints in traffic manager, refer to [Add, disable, enable or delete endpoints](/en-us/azure/traffic-manager/traffic-manager-manage-endpoints)
4. **Configure probe:** In the traffic manager page, select **Configuration**. In the configuration page, you need to change the monitor settings to probe at HTTP port 80 and relative path /adfs/probe

    ![Screenshot of Traffic Manager endpoint monitor settings with HTTP, port 80, and path /adfs/probe selected.](media/active-directory-adfs-in-azure-with-azure-traffic-manager/mystsconfig.png)

    Note

    **Ensure that the status of the endpoints is ONLINE once the configuration is complete**. If all endpoints are in 'degraded' state, Azure Traffic Manager will do a best attempt to route the traffic assuming that the diagnostics is incorrect and all endpoints are reachable.
5. **Modifying DNS records for Azure Traffic Manager:** Your federation service should be a CNAME to the Azure Traffic Manager DNS name. Create a CNAME in the public DNS records so that whoever is trying to reach the federation service actually reaches the Azure Traffic Manager.

    For example, to point the federation service fs.fabidentity.com to the Traffic Manager, you would need to update your DNS resource record to be the following:

    `fs.fabidentity.com IN CNAME mysts.trafficmanager.net`

## Test the routing and AD FS sign-in

### Routing test

A very basic test for the routing would be to try ping the federation service DNS name from a machine in each geographic region. Depending on the routing method chosen, the endpoint it actually pings will be reflected in the ping display. For example, if you selected the performance routing, then the endpoint nearest to the region of the client will be reached. Below is the snapshot of two pings from two different region client machines, one in EastAsia region and one in West US.

![Screenshot of East Asia and West US clients resolving fs.fabidentity.com to their regional endpoints.](media/active-directory-adfs-in-azure-with-azure-traffic-manager/pingtest.png)

 The East Asia client runs `ping fs.fabidentity.com`, which resolves to `eastfabsts.eastasia.cloudapp.azure.com`. The West US client runs the same command, which resolves to `westfabsts.westus.cloudapp.azure.com`. In both tests, all four requests time out and the packet statistics report 100 percent loss.

### AD FS sign-in test

The easiest way to test AD FS is by using the IdpInitiatedSignon.aspx page. In order to be able to do that, it is required to enable the IdpInitiatedSignOn on the AD FS properties. Follow the steps below to verify your AD FS setup

1. Run the below cmdlet on the AD FS server, using PowerShell, to set it to enabled. Set-AdfsProperties -EnableIdPInitiatedSignonPage $true
2. From any external machine access `https://<yourfederationservicedns>/adfs/ls/IdpInitiatedSignon.aspx`
3. You should see the AD FS page like below:

    ![Screenshot of the AD FS sign-in page prompting for organizational account credentials.](media/active-directory-adfs-in-azure-with-azure-traffic-manager/adfstest1.png)

    and on successful sign-in, it will provide you with a success message as shown below:

    ![Screenshot of the AD FS sign-in page confirming that the user is signed in.](media/active-directory-adfs-in-azure-with-azure-traffic-manager/adfstest2.png)

## Related links

- [Basic AD FS deployment in Azure](how-to-connect-fed-azure-adfs)
- [Microsoft Azure Traffic Manager](/en-us/azure/traffic-manager/)
- [Traffic Manager traffic routing methods](/en-us/azure/traffic-manager/traffic-manager-routing-methods)