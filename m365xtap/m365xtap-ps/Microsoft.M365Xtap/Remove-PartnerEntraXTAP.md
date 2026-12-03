---
external help file: Microsoft.M365Xtap-help.xml
Module Name: Microsoft.M365Xtap
online version: https://learn.microsoft.com/powershell/module/microsoft.m365xtap/remove-partnerentraxtap
title: Remove-PartnerEntraXTAP
description: "Removes a Cross-Tenant Access Policy partner configuration."
schema: 2.0.0
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# Remove-PartnerEntraXTAP

## SYNOPSIS

Removes a Cross-Tenant Access Policy partner configuration.

## SYNTAX

### Delete (Default)

```text
Remove-PartnerEntraXTAP
    -PartnerTenantId <Guid>
    [-PassThru]
    [-ApiVersion <String>]
    [-WhatIf]
    [-Confirm]
    [<CommonParameters>]
```

## DESCRIPTION

Deletes the entire partner entry for the specified tenant from the Cross-Tenant Access Policy.
Warning: This operation is irreversible. Removing a partner entry can affect multiple settings for that partner, including M365 Collaboration, App Service Connect, B2B, and M365 capabilities. Review the partner configuration and the applicable default settings before removing it.

## EXAMPLES

### Example 1: Remove a partner XTAP configuration

```powershell
Remove-PartnerEntraXTAP -PartnerTenantId "<partner-tenant-id>"
```

Prompts for confirmation then deletes the partner entry.

### Example 2: Remove without confirmation prompt

```powershell
Remove-PartnerEntraXTAP -PartnerTenantId "<partner-tenant-id>" -Confirm:$false
```

### Example 3: Remove and confirm success via PassThru

```powershell
$deleted = Remove-PartnerEntraXTAP -PartnerTenantId "<partner-tenant-id>" -PassThru
if ($deleted) {
    Write-Host "Partner entry removed successfully."
}
```

## PARAMETERS

### -PartnerTenantId

The tenant ID (GUID) of the partner whose configuration is to be removed.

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

- ConfirmImpact is set to High - PowerShell prompts for confirmation by default. Use -Confirm:$false to suppress.

## RELATED LINKS

[Microsoft.M365Xtap module](Microsoft.M365Xtap.md)

[DELETE /policies/crossTenantAccessPolicy/partners/{tenantId}](/graph/api/crosstenantaccesspolicyconfigurationpartner-delete?view=graph-rest-beta&preserve-view=true)

[New-PartnerEntraXTAP](New-PartnerEntraXTAP.md)

[Get-PartnerEntraXTAP](Get-PartnerEntraXTAP.md)

[Set-PartnerEntraXTAP](Set-PartnerEntraXTAP.md)
