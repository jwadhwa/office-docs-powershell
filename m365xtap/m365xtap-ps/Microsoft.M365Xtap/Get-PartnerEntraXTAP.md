---
external help file: Microsoft.M365Xtap-help.xml
Module Name: Microsoft.M365Xtap
online version: https://learn.microsoft.com/powershell/module/microsoft.m365xtap/get-partnerentraxtap
title: Get-PartnerEntraXTAP
description: "Gets partner Cross-Tenant Access Policy configurations scoped to M365 Collaboration and App Service Connect settings."
schema: 2.0.0
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# Get-PartnerEntraXTAP

## SYNOPSIS

Gets partner Cross-Tenant Access Policy configurations scoped to M365 Collaboration and App Service Connect settings.

## SYNTAX

### List (Default)

```text
Get-PartnerEntraXTAP
    [-Filter <String>]
    [-Sort <String[]>]
    [-Top <Int32>]
    [-Skip <Int32>]
    [-All]
    [-CountVariable <String>]
    [-PageSize <Int32>]
    [-ApiVersion <String>]
    [<CommonParameters>]
```

### Get

```text
Get-PartnerEntraXTAP
    -PartnerTenantId <Guid>
    [-ApiVersion <String>]
    [<CommonParameters>]
```

## DESCRIPTION

Retrieves Cross-Tenant Access Policy partner configurations. When -PartnerTenantId is omitted, partner configurations are listed. When -PartnerTenantId is supplied, the specific partner entry is returned.
The output is projected into a flat format matching the supported M365 Collaboration and App Service Connect settings.

## EXAMPLES

### Example 1: List all partner XTAP configurations

```powershell
Get-PartnerEntraXTAP
```

Returns partner XTAP configurations in the tenant, projected to the flat output format.

### Example 2: Get a specific partner XTAP configuration

```powershell
Get-PartnerEntraXTAP -PartnerTenantId "<partner-tenant-id>"
```

Returns the M365 Collaboration and App Service Connect settings for the specified partner tenant.

### Example 3: List all partner configurations with filtering

```powershell
Get-PartnerEntraXTAP -All
```

Returns all pages of partner configurations.

## PARAMETERS

### -Filter

OData $filter expression to filter results.

```yaml
Type: String
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sort

The properties used to sort the returned collection with the OData `$orderby` query option.

```yaml
Type: String[]
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Top

The maximum number of items to return with the OData `$top` query option.

```yaml
Type: Int32
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Skip

The number of items to skip with the OData `$skip` query option.

```yaml
Type: Int32
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -All

Retrieves all pages of results.

```yaml
Type: SwitchParameter
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -CountVariable

The name of a variable in which to store the collection count.

```yaml
Type: String
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PageSize

The page size requested when retrieving a collection.

```yaml
Type: Int32
Parameter Sets: List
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

### -PartnerTenantId

The tenant ID (GUID) of the partner to retrieve. When omitted, all partners are listed.

```yaml
Type: Guid
Parameter Sets: Get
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

PSCustomObject with properties:
- PartnerTenantId
- M365CollaborationInbound
- M365CollaborationInboundTargetUsers
- M365CollaborationOutbound
- M365CollaborationOutboundTargetUsers
- M365CollaborationOutboundTargetGroups
- AppServiceConnectInbound
- AppServiceConnectInboundTargetApplications.

## NOTES

To update a returned configuration, pass the desired values explicitly to Set-PartnerEntraXTAP. The parameter metadata does not declare pipeline input.

## RELATED LINKS

[Microsoft.M365Xtap module](Microsoft.M365Xtap.md)

[List partner-specific configurations using Microsoft Graph](/graph/api/crosstenantaccesspolicy-list-partners?view=graph-rest-beta&preserve-view=true)

[New-PartnerEntraXTAP](New-PartnerEntraXTAP.md)

[Set-PartnerEntraXTAP](Set-PartnerEntraXTAP.md)

[Remove-PartnerEntraXTAP](Remove-PartnerEntraXTAP.md)
