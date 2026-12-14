---
title: DHCP Logging Events for DNS Record Registrations | Microsoft Learn
description: This topic provides information about DHCP server logging events in Windows Server 2016.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-dns-events
platformId: 19ae76f9-9b85-51a9-47f8-e1aa31e0eb19
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: networking
ms.update-cycle: 1095-days
ms.topic: how-to
ms.author: roharwoo
author: robinharwood
ms.date: 2020-08-07T00:00:00Z
document_id: 1346caa3-4785-27e2-e1ca-986f57a4c663
document_version_independent_id: 7c9329a2-d778-9b3d-0e4a-4210eaaeae7e
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/networking/technologies/dhcp/dhcp-dns-events.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: networking/technologies/dhcp/dhcp-dns-events
moniker_range_name: ''
source_path: WindowsServerDocs/networking/technologies/dhcp/dhcp-dns-events.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/networking/technologies/dhcp/dhcp-dns-events.md
---

# DHCP Logging Events for DNS Record Registrations

DHCP server event logs now provide detailed information about DNS registration failures.

Note

In many cases, the reason for DNS record registration failures by DHCP servers is that a DNS Reverse-Lookup Zone is either configured incorrectly or not configured at all.

The following new DHCP events assist you to easily identify when DNS registrations are failing because of a misconfigured or missing DNS Reverse-Lookup Zone.

| ID | Event | Value |
| --- | --- | --- |
| 20317 | DHCPv4.ForwardRecordDNSFailure | Forward record registration for IPv4 address %1 and FQDN %2 failed with error %3. This is likely to be because the forward lookup zone for this record does not exist on the DNS server. |
| 20318 | DHCPv4.ForwardRecordDNSTimeout | Forward record registration for IPv4 address %1 and FQDN %2 failed with error %3. |
| 20319 | DHCPv4.PTRRecordDNSFailure | PTR record registration for IPv4 address %1 and FQDN %2 failed with error %3. This is likely to be because the reverse lookup zone for this record does not exist on the DNS server. |
| 20320 | DHCPv4.PTRRecordDNSTimeout | PTR record registration for IPv4 address %1 and FQDN %2 failed with error %3. |
| 20321 | DHCPv6.ForwardRecordDNSFailure | Forward record registration for IPv6 address %1 and FQDN %2 failed with error %3. This is likely to be because the forward lookup zone for this record does not exist on the DNS server. |
| 20322 | DHCPv6.ForwardRecordDNSTimeout | Forward record registration for IPv6 address %1 and FQDN %2 failed with error %3. |
| 20323 | DHCPv6.PTRRecordDNSFailure | PTR record registration for IPv6 address %1 and FQDN %2 failed with error %3. This is likely to be because the reverse lookup zone for this record does not exist on the DNS server. |
| 20324 | DHCPv6.PTRRecordDNSTimeout | PTR record registration for IPv6 address %1 and FQDN %2 failed with error %3. |
| 20325 | DHCPv4.ForwardRecordDNSError | PTR record registration for IPv4 address %1 and FQDN %2 failed with error %3 (%4). |
| 20326 | DHCPv6.ForwardRecordDNSError | Forward record registration for IPv6 address %1 and FQDN %2 failed with error %3 (%4) |
| 20327 | DHCPv6.PTRRecordDNSError | PTR record registration for IPv6 address %1 and FQDN %2 failed with error %3 (%4). |