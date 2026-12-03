---
external help file: Microsoft.M365Xtap-help.xml
Module Name: Microsoft.M365Xtap
online version: https://learn.microsoft.com/powershell/module/microsoft.m365xtap/new-partnerentraxtap
title: New-PartnerEntraXTAP
description: "Creates a cross-tenant access policy configuration for a partner organization."
schema: 2.0.0
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# New-PartnerEntraXTAP

## SYNOPSIS

Creates a cross-tenant access policy configuration for a partner organization.

## SYNTAX

### CreateWithM365Collaboration (Default)

```text
New-PartnerEntraXTAP
    -PartnerTenantId <Guid>
    [-M365CollaborationInbound <String>]
    [-M365CollaborationInboundTargetUsers <String[]>]
    [-M365CollaborationOutbound <String>]
    [-M365CollaborationOutboundTargetUsers <String[]>]
    [-M365CollaborationOutboundTargetGroups <String[]>]
    [-ApiVersion <String>]
    [-WhatIf]
    [-Confirm]
    [<CommonParameters>]
```

### CreateWithAppServiceConnect

```text
New-PartnerEntraXTAP
    -PartnerTenantId <Guid>
    -AppServiceConnectInbound <String>
    -AppServiceConnectInboundTargetApplications <String[]>
    [-ApiVersion <String>]
    [-WhatIf]
    [-Confirm]
    [<CommonParameters>]
```

## DESCRIPTION

Use New-PartnerEntraXTAP to create a partner-specific configuration for Microsoft 365 Collaboration or App Service Connect.
Use separate commands for the Microsoft 365 Collaboration and App Service Connect parameter sets. If a partner configuration already exists, use Set-PartnerEntraXTAP to update it.

## EXAMPLES

### Example 1: Allow all users inbound and outbound M365 collaboration

```powershell
New-PartnerEntraXTAP `
    -PartnerTenantId "<partner-tenant-id>" `
    -M365CollaborationInbound "Allowed" `
    -M365CollaborationInboundTargetUsers "AllUsers" `
    -M365CollaborationOutbound "Allowed" `
    -M365CollaborationOutboundTargetUsers "AllUsers"
```

Creates a partner entry that allows all inbound collaboration from the partner tenant and all outbound collaboration to it.

### Example 2: Block specific outbound groups from M365 collaboration

```powershell
New-PartnerEntraXTAP `
    -PartnerTenantId "<partner-tenant-id>" `
    -M365CollaborationOutbound "Blocked" `
    -M365CollaborationOutboundTargetGroups "<group-object-id>"
```

Creates a partner entry that blocks a specific group from outbound M365 collaboration with the partner tenant.

### Example 3: Allow inbound collaboration for specific users only

```powershell
New-PartnerEntraXTAP `
    -PartnerTenantId "<partner-tenant-id>" `
    -M365CollaborationInbound "Allowed" `
    -M365CollaborationInboundTargetUsers "<partner-user-object-id-1>",
                                         "<partner-user-object-id-2>"
```

Creates a partner entry allowing only two specific users inbound M365 collaboration from the partner tenant.

### Example 4: Allow an application inbound via App Service Connect

```powershell
New-PartnerEntraXTAP `
    -PartnerTenantId "<partner-tenant-id>" `
    -AppServiceConnectInbound "Allowed" `
    -AppServiceConnectInboundTargetApplications "<application-object-id>"
```

Creates a partner entry allowing inbound App Service Connect access for the specified application.

## PARAMETERS

### -PartnerTenantId

The tenant ID (GUID) of the external partner organisation for which the Cross-Tenant Access Policy partner entry is created.

```yaml
Type: Guid
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -M365CollaborationInbound

The access type for M365 collaboration inbound. Controls whether external users from the partner tenant are allowed or blocked. Requires -M365CollaborationInboundTargetUsers.

```yaml
Type: String
Parameter Sets: CreateWithM365Collaboration
Aliases:
Accepted values: Allowed, Blocked

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -M365CollaborationInboundTargetUsers

User object IDs or the special value "AllUsers" for M365 collaboration inbound. Required when -M365CollaborationInbound is specified.

```yaml
Type: String[]
Parameter Sets: CreateWithM365Collaboration
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -M365CollaborationOutbound

The access type for M365 collaboration outbound. Controls whether your users/groups can collaborate outbound to the partner tenant. Requires at least one of -M365CollaborationOutboundTargetUsers or -M365CollaborationOutboundTargetGroups.

```yaml
Type: String
Parameter Sets: CreateWithM365Collaboration
Aliases:
Accepted values: Allowed, Blocked

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -M365CollaborationOutboundTargetUsers

User object IDs or "AllUsers" for M365 collaboration outbound.

```yaml
Type: String[]
Parameter Sets: CreateWithM365Collaboration
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -M365CollaborationOutboundTargetGroups

Group object IDs for M365 collaboration outbound.

```yaml
Type: String[]
Parameter Sets: CreateWithM365Collaboration
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ApiVersion

Selects the Microsoft Graph API version used by the command. The source reference specifies `v1.0` as the default. Use `beta` for capabilities that require the beta endpoint. Microsoft Graph beta APIs are subject to change and are not supported for production applications.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: v1.0
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf

Shows what would happen if the cmdlet runs. The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm

Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -AppServiceConnectInbound

The access type for App Service Connect inbound. Required when using CreateWithAppServiceConnect. Requires -AppServiceConnectInboundTargetApplications.

```yaml
Type: String
Parameter Sets: CreateWithAppServiceConnect
Aliases:
Accepted values: Allowed, Blocked

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AppServiceConnectInboundTargetApplications

Application object IDs or "AllApplications" for App Service Connect inbound.

```yaml
Type: String[]
Parameter Sets: CreateWithAppServiceConnect
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters

This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## INPUTS

### None

This cmdlet does not accept pipeline input.

## OUTPUTS

### System.Management.Automation.PSCustomObject

The output is projected as a flat PSCustomObject with properties:

| **Property** | **Description** |
| --- | --- |
| PartnerTenantId | The partner tenant GUID |
| M365CollaborationInbound | Allowed or Blocked |
| M365CollaborationInboundTargetUsers | User IDs configured |
| M365CollaborationOutbound | Allowed or Blocked |
| M365CollaborationOutboundTargetUsers | User IDs configured |
| M365CollaborationOutboundTargetGroups | Group IDs configured |
| AppServiceConnectInbound | Allowed or Blocked |
| AppServiceConnectInboundTargetApplications | Application IDs configured |

## NOTES

- A partner entry can only be created once per partner tenant. Use Set-PartnerEntraXTAP for subsequent changes.
- M365CollaborationInbound doesn't support group targets. M365CollaborationOutbound supports group-based outbound scoping.

## RELATED LINKS

[Microsoft.M365Xtap module](Microsoft.M365Xtap.md)

[Create a partner-specific configuration using Microsoft Graph](/graph/api/crosstenantaccesspolicy-post-partners?view=graph-rest-beta&preserve-view=true)

[Get-PartnerEntraXTAP](Get-PartnerEntraXTAP.md)

[Set-PartnerEntraXTAP](Set-PartnerEntraXTAP.md)

[Remove-PartnerEntraXTAP](Remove-PartnerEntraXTAP.md)
