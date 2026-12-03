---
external help file: Microsoft.M365Xtap-help.xml
Module Name: Microsoft.M365Xtap
online version: https://learn.microsoft.com/powershell/module/microsoft.m365xtap/set-defaultentraxtap
title: Set-DefaultEntraXTAP
description: "Updates the tenant-wide default Cross-Tenant Access Policy configuration for M365 Collaboration or App Service Connect settings."
schema: 2.0.0
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# Set-DefaultEntraXTAP

## SYNOPSIS

Updates the tenant-wide default Cross-Tenant Access Policy configuration for M365 Collaboration or App Service Connect settings.

## SYNTAX

### UpdateWithM365Collaboration (Default)

```text
Set-DefaultEntraXTAP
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
Set-DefaultEntraXTAP
    -AppServiceConnectInbound <String>
    -AppServiceConnectInboundTargetApplications <String[]>
    [-PassThru]
    [-ApiVersion <String>]
    [-WhatIf]
    [-Confirm]
    [<CommonParameters>]
```

## DESCRIPTION

Updates the tenant-wide default Cross-Tenant Access Policy configuration. Default settings provide a baseline where applicable partner-specific settings don't override them.
This cmdlet doesn't have a -PartnerTenantId parameter because it targets the tenant-wide default configuration.
> [!IMPORTANT]
> Changes to default settings can affect multiple external organizations. Review the intended scope before running these commands

## EXAMPLES

### Example 1: Allow all users inbound by default

```powershell
Set-DefaultEntraXTAP `
    -M365CollaborationInbound            "Allowed" `
    -M365CollaborationInboundTargetUsers "AllUsers"
```

### Example 2: Block all outbound collaboration by default

```powershell
Set-DefaultEntraXTAP `
    -M365CollaborationOutbound              "Blocked" `
    -M365CollaborationOutboundTargetUsers   "AllUsers"
```

### Example 3: Configure both inbound and outbound in one call

```powershell
Set-DefaultEntraXTAP `
    -M365CollaborationInbound               "Allowed" `
    -M365CollaborationInboundTargetUsers    "AllUsers" `
    -M365CollaborationOutbound              "Allowed" `
    -M365CollaborationOutboundTargetUsers   "AllUsers"
```

### Example 4: Allow an application inbound via App Service Connect by default

```powershell
Set-DefaultEntraXTAP `
    -AppServiceConnectInbound                  "Allowed" `
    -AppServiceConnectInboundTargetApplications "<application-object-id>"
```

## PARAMETERS

### -M365CollaborationInbound

The access type for M365 collaboration inbound at the default/tenant level.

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

User object IDs or "AllUsers". Required when -M365CollaborationInbound is specified.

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

The access type for M365 collaboration outbound at the default/tenant level.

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

User object IDs or "AllUsers" for outbound. Conditional - required with -M365CollaborationOutbound if no groups specified.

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

Group object IDs for outbound. Conditional - required with -M365CollaborationOutbound if no users specified.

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

The access type for App Service Connect inbound. Required in the UpdateWithAppServiceConnect parameter set.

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

Application object IDs or "AllApplications". Required when -AppServiceConnectInbound is specified.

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

For the returned properties, see [Get-DefaultEntraXTAP](Get-DefaultEntraXTAP.md).

## NOTES

- -AppServiceConnectInbound must be explicitly provided to enter the UpdateWithAppServiceConnect parameter set.

## RELATED LINKS

[Microsoft.M365Xtap module](Microsoft.M365Xtap.md)

[Update the default configuration using Microsoft Graph](/graph/api/crosstenantaccesspolicyconfigurationdefault-update?view=graph-rest-beta&preserve-view=true)

[Get-DefaultEntraXTAP](Get-DefaultEntraXTAP.md)

[Reset-DefaultEntraXTAP](Reset-DefaultEntraXTAP.md)
