---
external help file: Microsoft.M365Xtap-help.xml
Module Name: Microsoft.M365Xtap
online version: https://learn.microsoft.com/powershell/module/microsoft.m365xtap/remove-partnerm365xtapcapability
title: Remove-PartnerM365XTAPCapability
description: "Removes an M365 capability entry from a Cross-Tenant Access Policy partner configuration."
schema: 2.0.0
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# Remove-PartnerM365XTAPCapability

## SYNOPSIS

Removes an M365 capability entry from a Cross-Tenant Access Policy partner configuration.

## SYNTAX

### Delete (Default)

```text
Remove-PartnerM365XTAPCapability
    -PartnerTenantId <Guid>
    -CapabilityId <String>
    [-PassThru]
    [-ApiVersion <String>]
    [-WhatIf]
    [-Confirm]
    [<CommonParameters>]
```

## DESCRIPTION

Deletes a specific M365 capability entry from a partner XTAP configuration.

## EXAMPLES

### Example 1: Remove a specific M365 capability

```powershell
Remove-PartnerM365XTAPCapability `
    -PartnerTenantId "<partner-tenant-id>" `
    -CapabilityId "crossTenantCalendarAvailabilityBasic"
```

### Example 2: Remove with PassThru

```powershell
Remove-PartnerM365XTAPCapability `
    -PartnerTenantId "<partner-tenant-id>" `
    -CapabilityId "crossTenantMailTipsAll" `
    -PassThru
```

## PARAMETERS

### -PartnerTenantId

The partner tenant ID (GUID).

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

### -CapabilityId

The OData type name / key of the capability to remove.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru

Returns $true on successful deletion.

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

### CommonParameters

This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## INPUTS

### None

This cmdlet does not accept pipeline input.

## OUTPUTS

### System.Boolean

System.Boolean when -PassThru is specified.

## NOTES

Connect to Microsoft Graph before running this cmdlet. For installation, authentication, and policy scope guidance, see [Microsoft 365 cross-tenant access PowerShell](/powershell/m365xtap-powershell/).

## RELATED LINKS

[Microsoft.M365Xtap module](Microsoft.M365Xtap.md)

[Delete a Microsoft 365 capability for a partner using Microsoft Graph](/graph/api/crosstenantaccesspolicyconfigurationpartner-delete-m365capabilities?view=graph-rest-beta&preserve-view=true)

[New-PartnerM365XTAPCapability](New-PartnerM365XTAPCapability.md)

[Get-PartnerM365XTAPCapability](Get-PartnerM365XTAPCapability.md)

[Set-PartnerM365XTAPCapability](Set-PartnerM365XTAPCapability.md)
