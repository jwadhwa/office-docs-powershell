---
external help file: Microsoft.M365Xtap-help.xml
Module Name: Microsoft.M365Xtap
online version: https://learn.microsoft.com/powershell/module/microsoft.m365xtap/set-partnerentraxtap
title: Set-PartnerEntraXTAP
description: "Updates an existing Cross-Tenant Access Policy partner configuration for M365 Collaboration (inbound/outbound) or App Service Connect (inbound) settings."
schema: 2.0.0
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# Set-PartnerEntraXTAP

## SYNOPSIS

Updates an existing Cross-Tenant Access Policy partner configuration for M365 Collaboration (inbound/outbound) or App Service Connect (inbound) settings.

## SYNTAX

### UpdateWithM365Collaboration (Default)

```text
Set-PartnerEntraXTAP
    -PartnerTenantId <Guid>
    [-M365CollaborationInbound <String>]
    [-M365CollaborationInboundTargetUsers <String[]>]
    [-M365CollaborationOutbound <String>]
    [-M365CollaborationOutboundTargetUsers <String[]>]
    [-M365CollaborationOutboundTargetGroups <String[]>]
    [-PassThru]
    [-ApiVersion <String>]
    [-WhatIf]
    [-Confirm]
    [<CommonParameters>]
```

### UpdateWithAppServiceConnect

```text
Set-PartnerEntraXTAP
    -PartnerTenantId <Guid>
    -AppServiceConnectInbound <String>
    -AppServiceConnectInboundTargetApplications <String[]>
    [-PassThru]
    [-ApiVersion <String>]
    [-WhatIf]
    [-Confirm]
    [<CommonParameters>]
```

## DESCRIPTION

Updates an existing partner entry in the Cross-Tenant Access Policy.
Use the parameter set for the configuration area you want to update. Each update call is scoped: only the properties you specify are sent to the API; other settings are left unchanged.

## EXAMPLES

### Example 1: Update inbound to allow all users

```powershell
Set-PartnerEntraXTAP `
    -PartnerTenantId "<partner-tenant-id>" `
    -M365CollaborationInbound "Allowed" `
    -M365CollaborationInboundTargetUsers "AllUsers"
```

Updates only the inbound setting for the partner. Outbound and AppServiceConnect settings are not affected.

### Example 2: Block a specific group from outbound collaboration

```powershell
Set-PartnerEntraXTAP `
    -PartnerTenantId "<partner-tenant-id>" `
    -M365CollaborationOutbound "Blocked" `
    -M365CollaborationOutboundTargetGroups "<group-object-id>"
```

### Example 3: Configure both inbound users and outbound users in one call

```powershell
Set-PartnerEntraXTAP `
    -PartnerTenantId "<partner-tenant-id>" `
    -M365CollaborationInbound "Allowed" `
    -M365CollaborationInboundTargetUsers "AllUsers" `
    -M365CollaborationOutbound "Allowed" `
    -M365CollaborationOutboundTargetUsers "AllUsers"
```

### Example 4: Block a specific application inbound via App Service Connect

```powershell
Set-PartnerEntraXTAP `
    -PartnerTenantId "<partner-tenant-id>" `
    -AppServiceConnectInbound "Blocked" `
    -AppServiceConnectInboundTargetApplications "<application-object-id>"
```

## PARAMETERS

### -PartnerTenantId

The tenant ID (GUID) of the external partner organization whose existing configuration is updated.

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
Parameter Sets: UpdateWithM365Collaboration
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
Parameter Sets: UpdateWithM365Collaboration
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
Parameter Sets: UpdateWithM365Collaboration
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
Parameter Sets: UpdateWithM365Collaboration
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
Parameter Sets: UpdateWithM365Collaboration
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru

Returns the updated object. By default, this cmdlet generates no output.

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

The access type for App Service Connect inbound. Required when using UpdateWithAppServiceConnect. Requires -AppServiceConnectInboundTargetApplications.

```yaml
Type: String
Parameter Sets: UpdateWithAppServiceConnect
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
Parameter Sets: UpdateWithAppServiceConnect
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

The updated object is returned only when **-PassThru** is specified.

For the returned properties, see [Get-PartnerEntraXTAP](Get-PartnerEntraXTAP.md).

## NOTES

- To update App Service Connect settings, -AppServiceConnectInbound is required.

## RELATED LINKS

[Microsoft.M365Xtap module](Microsoft.M365Xtap.md)

[Update a partner-specific configuration using Microsoft Graph](/graph/api/crosstenantaccesspolicyconfigurationpartner-update?view=graph-rest-beta&preserve-view=true)

[New-PartnerEntraXTAP](New-PartnerEntraXTAP.md)

[Get-PartnerEntraXTAP](Get-PartnerEntraXTAP.md)

[Remove-PartnerEntraXTAP](Remove-PartnerEntraXTAP.md)
