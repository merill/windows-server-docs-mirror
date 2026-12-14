---
title: import diskshadow | Microsoft Learn
description: Reference article for the import command, which imports a transportable shadow copy from a loaded metadata file into the system.
canonicalUrl: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/import
platformId: 900428e5-d05b-db2a-fd90-1a8aadafe442
locale: en-us
uhfHeaderId: MSDocsHeader-WindowsServer
page_type: conceptual
breadcrumb_path: /windows-server/breadcrumbs/toc.json
feedback_system: Standard
recommendations: true
ms.service: windows-server
ms.subservice: windows-commands
ms.update-cycle: 1095-days
ms.topic: reference
author: robinharwood
ms.author: roharwoo
ms.date: 2017-10-16T00:00:00Z
document_id: 714d5946-951e-8655-fb80-3f6efb38d502
document_version_independent_id: 6b6a2646-3be5-cc98-50b2-49d9e89d7d2e
original_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs-pr/blob/live/WindowsServerDocs/administration/windows-commands/import.md
site_name: Docs
depot_name: MSDN.WindowsServerDocs-pr
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.WindowsServerDocs-pr/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: administration/windows-commands/import
moniker_range_name: ''
source_path: WindowsServerDocs/administration/windows-commands/import.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/windowsserverdocs/blob/main/WindowsServerDocs/administration/windows-commands/import.md
---

# import diskshadow

Imports a transportable shadow copy from a loaded metadata file into the system.

> 
> [IMPORTANT] Before you can use this command, you must use the [load metadata command](load-metadata) to load a DiskShadow metadata file.

## Syntax

```
import
```

#### Remarks

- Transportable shadow copies aren't stored on the system immediately. Their details are stored in a Backup Components Document XML file, which DiskShadow automatically requests and saves in a .cab metadata file in the working directory. Use the [set metadata command](set-metadata) to change the path and name of this XML file.

## Examples

The following is a sample DiskShadow script that demonstrates the use of the **import** command:

```
#Sample DiskShadow script demonstrating IMPORT
SET CONTEXT PERSISTENT
SET CONTEXT TRANSPORTABLE
SET METADATA transHWshadow_p.cab
#P: is the volume supported by the Hardware Shadow Copy provider
ADD VOLUME P:
CREATE
END BACKUP
#The (transportable) shadow copy is not in the system yet.
#You can reset or exit now if you wish.

LOAD METADATA transHWshadow_p.cab
IMPORT
#The shadow copy will now be loaded into the system.
```

## Related links

- [Command-Line Syntax Key](command-line-syntax-key)
- [diskshadow command](diskshadow)