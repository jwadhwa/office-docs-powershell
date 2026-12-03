---
external help file: Microsoft.M365Xtap-help.xml
Module Name: Microsoft.M365Xtap
online version: https://learn.microsoft.com/powershell/module/microsoft.m365xtap/get-defaultm365xtapcapability
title: Get-DefaultM365XTAPCapability
description: "Gets one or all M365 capability entries from the tenant-wide default Cross-Tenant Access Policy configuration."
schema: 2.0.0
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# Get-DefaultM365XTAPCapability

## SYNOPSIS

Gets one or all M365 capability entries from the tenant-wide default Cross-Tenant Access Policy configuration.

## SYNTAX

### List (Default)

```text
Get-DefaultM365XTAPCapability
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
Get-DefaultM365XTAPCapability
    -CapabilityId <String>
    [-ApiVersion <String>]
    [<CommonParameters>]
```

## DESCRIPTION

Retrieves M365 capability entries from the default XTAP configuration.

## EXAMPLES

### Example 1: List all default M365 capabilities

```powershell
Get-DefaultM365XTAPCapability
```

### Example 2: Get a specific default capability

```powershell
Get-DefaultM365XTAPCapability -CapabilityId "crossTenantCalendarAvailabilityBasic"
```

## PARAMETERS

### -Filter

An OData `$filter` expression used to filter the returned collection.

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

### -CapabilityId

The capability key to retrieve. When omitted, all capabilities are returned.

```yaml
Type: String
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

PSCustomObject with:
- CapabilityId
- LastModifiedDateTime
- IsAllowed
- IncludedUsers
- IncludedGroups
- ExcludedUsers
- ExcludedGroups

## NOTES

Connect to Microsoft Graph before running this cmdlet. For installation, authentication, and policy scope guidance, see [Microsoft 365 cross-tenant access PowerShell](/powershell/m365xtap-powershell/).

## RELATED LINKS

[Microsoft.M365Xtap module](Microsoft.M365Xtap.md)

[List Microsoft 365 capabilities for the default policy using Microsoft Graph](/graph/api/crosstenantaccesspolicyconfigurationdefault-list-m365capabilities?view=graph-rest-beta&preserve-view=true)

[New-DefaultM365XTAPCapability](New-DefaultM365XTAPCapability.md)

[Set-DefaultM365XTAPCapability](Set-DefaultM365XTAPCapability.md)
