---
external help file: Microsoft.M365Xtap-help.xml
Module Name: Microsoft.M365Xtap
online version: https://learn.microsoft.com/powershell/module/microsoft.m365xtap/get-defaultentraxtap
title: Get-DefaultEntraXTAP
description: "Gets the tenant-wide default Cross-Tenant Access Policy configuration, scoped to M365 Collaboration and App Service Connect settings."
schema: 2.0.0
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# Get-DefaultEntraXTAP

## SYNOPSIS

Gets the tenant-wide default Cross-Tenant Access Policy configuration, scoped to M365 Collaboration and App Service Connect settings.

## SYNTAX

### Get (Default)

```text
Get-DefaultEntraXTAP
    [-ApiVersion <String>]
    [<CommonParameters>]
```

## DESCRIPTION

Retrieves the tenant-wide default Cross-Tenant Access Policy (XTAP) configuration. The default configuration defines the baseline settings used where applicable partner-specific settings don't override them.
This cmdlet only fetches and projects the three properties configurable through Set-DefaultEntraXTAP:
- M365CollaborationInbound
- M365CollaborationOutbound
- AppServiceConnectInbound
The Id field is also included for reference.

## EXAMPLES

### Example 1: Get the default XTAP configuration

Returns the flat output object showing the default M365 Collaboration and App Service Connect settings.
The following output is an example.

```powershell
Get-DefaultEntraXTAP
```

```text
Id                                                                                  : 00000000-0000-0000-0000-000000000000
M365CollaborationInbound                                   : Allowed
M365CollaborationInboundTargetUsers              : {AllUsers}
M365CollaborationOutbound                                : Blocked
M365CollaborationOutboundTargetUsers           :
M365CollaborationOutboundTargetGroups        : {<group-object-id>}
AppServiceConnectInbound                                   : Allowed
AppServiceConnectInboundTargetApplications  : {AllApplications}
```

The values in the output depend on your tenant's configuration.

## PARAMETERS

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

### CommonParameters

This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## INPUTS

### None

This cmdlet does not accept pipeline input.

## OUTPUTS

### System.Management.Automation.PSCustomObject

- PSCustomObject with properties:
- Id
- M365CollaborationInbound
- M365CollaborationInboundTargetUsers
- M365CollaborationOutbound
- M365CollaborationOutboundTargetUsers
- M365CollaborationOutboundTargetGroups
- AppServiceConnectInbound
- AppServiceConnectInboundTargetApplications.

## NOTES

- The $select OData query is fixed internally to id, m365CollaborationInbound, m365CollaborationOutbound, appServiceConnectInbound.

## RELATED LINKS

[Microsoft.M365Xtap module](Microsoft.M365Xtap.md)

[GET /policies/crossTenantAccessPolicy/default](/graph/api/crosstenantaccesspolicyconfigurationdefault-get?view=graph-rest-beta&preserve-view=true)

[Set-DefaultEntraXTAP](Set-DefaultEntraXTAP.md)

[Reset-DefaultEntraXTAP](Reset-DefaultEntraXTAP.md)
