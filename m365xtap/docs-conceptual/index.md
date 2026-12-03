---
title: Microsoft 365 cross-tenant access PowerShell
description: Learn how to use the Microsoft.M365Xtap PowerShell module to configure Microsoft 365 collaboration, App Service Connect, and Microsoft 365 capabilities.
ms.date: 12/03/2026
ms.topic: overview
ms.service: m365xtap-powershell
---

# Microsoft 365 cross-tenant access PowerShell

## Overview

Microsoft 365 Cross-Tenant Access Policy can be configured using [Microsoft Graph APIs](/graph/api/resources/crosstenantaccesspolicy-overview) and the corresponding [Microsoft Graph PowerShell cmdlets](/powershell/module/microsoft.graph.beta.identity.signins/?view=graph-powershell-beta&preserve-view=true), including those in the Microsoft.Graph.Beta.Identity.SignIns Module. Available operations depend on the feature and API version, and some tasks require constructing nested request bodies or supplying Graph-specific parameters.

To simplify this experience, the **Microsoft.M365Xtap** version 1.0.0 PowerShell module is available in the PowerShell Gallery. It simplifies supported configuration operations for **Microsoft 365 Collaboration, App Service Connect, and Microsoft 365 capabilities**, using Microsoft Graph as the underlying management interface.

These custom cmdlets provide an additional, administrator-friendly interface to the underlying policy resources. They do not define a separate policy model or replace the existing Microsoft Graph interfaces.

### Scope definition

The **Microsoft.M365Xtap** module provides cmdlets for partner-specific settings and tenant-wide default settings. Choose the scope based on whether you want to configure settings for one external organization or change your organization's baseline configuration.

#### Policy scope

| **Policy Scope** | **Applies to** | **Cmdlet prefix** |
| --- | --- | --- |
| Partner | Configure settings for a specific external tenant. | \*-PartnerEntraXTAP and \*-PartnerM365XTAPCapability |
| Default | Configure tenant-wide baseline settings used where applicable partner-specific settings do not override them. | \*-DefaultEntraXTAP and \*-DefaultM365XTAPCapability |

> [!IMPORTANT]
> Changes to default settings apply to all external organizations unless overridden by partner-specific settings. Test with partner-specific settings for one external organization before changing defaults. Check whether each capability supports partner-specific settings, default settings, or both.

#### Module functionality

The module provides cmdlets for the following configuration areas. Each area controls a different aspect of cross-tenant access.

| **Configuration Area** | **What can you configure** |
| --- | --- |
| Microsoft 365 Collaboration | Inbound collaboration for users from an external tenant, and outbound collaboration for users and groups in your tenant. |
| App Service Connect | Inbound access for specified applications from an external tenant. |
| Microsoft 365 capabilities | Inbound access for individual capabilities, such as calendar availability or MailTips, with resource scoping through included or excluded users and groups. |

> [!IMPORTANT]
> For capability settings, use user and group IDs from your tenant, not the partner tenant. For example, to share calendar availability, include the users whose calendars you want to make available. These parameters do not select the partner users who can view those calendars.

### Prerequisites

Before using the custom cmdlets, ensure that you have a supported version of PowerShell, the required modules, and the permissions and administrator role for the operations you want to perform.

| Requirement | Details |
| --- | --- |
| PowerShell | Windows PowerShell 5.1, or PowerShell 7 or later |
| Module | **Microsoft.M365Xtap** version 1.0.0. |
| Dependency | **Microsoft.Graph.Authentication**. Install it separately if it isn't already available. |
| Permissions and roles | The required Microsoft Graph permissions and administrator role depend on the operation. See the [Microsoft Graph permissions overview](/graph/permissions-overview) and the permissions section of the relevant Microsoft Graph API reference. |

#### Installation guide

Install the Microsoft.M365Xtap module for the current user:

```powershell
Install-Module -Name Microsoft.M365Xtap -Scope CurrentUser
```

To update the module to a newer version:

```powershell
Update-Module -Name Microsoft.M365Xtap
```

#### Verify your installation

After installing the module, verify your PowerShell version and confirm that the required modules are available.

1. Check your PowerShell version:

   ```powershell
   $PSVersionTable | Select-Object PSVersion, PSEdition
   ```

   Expected result: The output shows your PowerShell version and edition. Confirm that your version is supported by the module.

2. Check the installed modules:

   ```powershell
   Get-Module -ListAvailable Microsoft.M365Xtap, Microsoft.Graph.Authentication |
       Select-Object Name, Version, Path
   ```

   Expected result: Both Microsoft.M365Xtap and Microsoft.Graph.Authentication appear in the results. Confirm that at least one available version of Microsoft.Graph.Authentication is 2.0.0 or later. Multiple versions might be listed.

3. Verify that the module loads:

   ```powershell
   Import-Module Microsoft.M365Xtap -ErrorAction Stop
   Get-Command -Module Microsoft.M365Xtap
   ```

   Expected result: The import completes without an error, and the second command lists the available custom cmdlets, such as Get-PartnerEntraXTAP and Get-DefaultEntraXTAP.

   If the import reports that Microsoft.Graph.Authentication is missing, install it and repeat step 3:

   ```powershell
   Install-Module Microsoft.Graph.Authentication -MinimumVersion 2.0.0 -Scope CurrentUser
   ```

These checks don't sign you in or change tenant settings.

#### Sign in to Microsoft Graph

Before running the custom cmdlets, connect to Microsoft Graph with the permissions needed for your task. For example, to start a **read-only** session:

```powershell
Connect-MgGraph -Scopes 'Policy.Read.All'
```

Follow the sign-in prompts. Depending on your organization's settings, an administrator might need to grant consent.

To check the active session:

```powershell
Get-MgContext | Select-Object AuthType, Scopes
```

**Expected result:** The output shows the authentication type and permissions for the session. For this example, check that Policy.Read.All appears in the scopes.

To create, update, remove, or reset settings, connect with the permissions required for the specific operation. For more information about sign-in methods, see [Use Microsoft Graph PowerShell authentication commands](/powershell/microsoftgraph/authentication-commands).

### Microsoft Graph API version

Use the optional -ApiVersion parameter to choose which Microsoft Graph API version a cmdlet uses.
For example, to select the beta API when reading a partner configuration:

```powershell
Get-PartnerEntraXTAP -PartnerTenantId '<partner-tenant-id>' -ApiVersion beta
```

Replace \<partner-tenant-id\> with the partner's tenant ID. This command requires a Microsoft Graph connection and the appropriate permissions.

> [!NOTE]
> Microsoft Graph beta APIs are subject to change and aren't supported for use in production applications. For more information, see [Use the Microsoft Graph beta endpoint](/graph/versioning-and-support).

The following capabilities are available only in beta and require `-ApiVersion beta`:

- `crossTenantUserDataMigration`
- `crossTenantGroupDataMigration`
- `crossTenantLabelSync`

If you use one of these capabilities without -ApiVersion beta, the cmdlet stops before calling Microsoft Graph and tells you to add -ApiVersion beta.

## Cmdlet reference

For syntax, parameters, examples, and output details, see the [Microsoft.M365Xtap module reference](/powershell/module/microsoft.m365xtap/).

| Cmdlet | Description |
| --- | --- |
| [New-PartnerEntraXTAP](/powershell/module/microsoft.m365xtap/new-partnerentraxtap) | Creates a cross-tenant access policy configuration for a partner organization. |
| [Get-PartnerEntraXTAP](/powershell/module/microsoft.m365xtap/get-partnerentraxtap) | Gets partner Cross-Tenant Access Policy configurations scoped to M365 Collaboration and App Service Connect settings. |
| [Set-PartnerEntraXTAP](/powershell/module/microsoft.m365xtap/set-partnerentraxtap) | Updates an existing Cross-Tenant Access Policy partner configuration for M365 Collaboration (inbound/outbound) or App Service Connect (inbound) settings. |
| [Remove-PartnerEntraXTAP](/powershell/module/microsoft.m365xtap/remove-partnerentraxtap) | Removes a Cross-Tenant Access Policy partner configuration. |
| [Get-DefaultEntraXTAP](/powershell/module/microsoft.m365xtap/get-defaultentraxtap) | Gets the tenant-wide default Cross-Tenant Access Policy configuration, scoped to M365 Collaboration and App Service Connect settings. |
| [Set-DefaultEntraXTAP](/powershell/module/microsoft.m365xtap/set-defaultentraxtap) | Updates the tenant-wide default Cross-Tenant Access Policy configuration for M365 Collaboration or App Service Connect settings. |
| [Reset-DefaultEntraXTAP](/powershell/module/microsoft.m365xtap/reset-defaultentraxtap) | Reset any changes made to the default configuration in a cross-tenant access policy back to the system default. |
| [New-PartnerM365XTAPCapability](/powershell/module/microsoft.m365xtap/new-partnerm365xtapcapability) | Creates a new Microsoft 365 capability entry on a Cross-Tenant Access Policy partner configuration. |
| [Get-PartnerM365XTAPCapability](/powershell/module/microsoft.m365xtap/get-partnerm365xtapcapability) | Gets Microsoft 365 capability entries from a Cross-Tenant Access Policy partner configuration. |
| [Set-PartnerM365XTAPCapability](/powershell/module/microsoft.m365xtap/set-partnerm365xtapcapability) | Updates an existing M365 capability entry on a Cross-Tenant Access Policy partner configuration. |
| [Remove-PartnerM365XTAPCapability](/powershell/module/microsoft.m365xtap/remove-partnerm365xtapcapability) | Removes an M365 capability entry from a Cross-Tenant Access Policy partner configuration. |
| [New-DefaultM365XTAPCapability](/powershell/module/microsoft.m365xtap/new-defaultm365xtapcapability) | Creates a new Microsoft 365 capability entry on the tenant-wide default Cross-Tenant Access Policy configuration. |
| [Get-DefaultM365XTAPCapability](/powershell/module/microsoft.m365xtap/get-defaultm365xtapcapability) | Gets one or all M365 capability entries from the tenant-wide default Cross-Tenant Access Policy configuration. |
| [Set-DefaultM365XTAPCapability](/powershell/module/microsoft.m365xtap/set-defaultm365xtapcapability) | Updates an existing M365 capability entry on the tenant-wide default Cross-Tenant Access Policy configuration. |
