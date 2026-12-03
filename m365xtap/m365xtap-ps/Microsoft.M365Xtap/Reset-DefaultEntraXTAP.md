---
external help file: Microsoft.M365Xtap-help.xml
Module Name: Microsoft.M365Xtap
online version: https://learn.microsoft.com/powershell/module/microsoft.m365xtap/reset-defaultentraxtap
title: Reset-DefaultEntraXTAP
description: "Reset any changes made to the default configuration in a cross-tenant access policy back to the system default."
schema: 2.0.0
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# Reset-DefaultEntraXTAP

## SYNOPSIS

Reset any changes made to the default configuration in a cross-tenant access policy back to the system default.

## SYNTAX

### Delete (Default)

```text
Reset-DefaultEntraXTAP
    [-PassThru]
    [-ApiVersion <String>]
    [-WhatIf]
    [-Confirm]
    [<CommonParameters>]
```

## DESCRIPTION

Resets the tenant-wide default XTAP configuration. This cmdlet doesn't require -PartnerTenantId because it targets the tenant-wide default configuration.
> [!WARNING]
> Resetting default settings can affect multiple external organizations and settings beyond Microsoft 365 Collaboration. Review the impact and obtain approval before running this command.

After resetting, retrieve the default configuration with **Get-DefaultEntraXTAP** and review the returned settings. The cmdlet returns a flattened view and does not include every property of the underlying Microsoft Graph resource.

## EXAMPLES

### Example 1: Reset the default XTAP configuration

```powershell
Reset-DefaultEntraXTAP
```

### Example 2: Reset without confirmation

```powershell
Reset-DefaultEntraXTAP -Confirm:$false
```

## PARAMETERS

### -PassThru

Returns $true on successful reset.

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

- ConfirmImpact is High. Use -Confirm:$false to suppress the prompt.

## RELATED LINKS

[Microsoft.M365Xtap module](Microsoft.M365Xtap.md)

[Reset the default configuration using Microsoft Graph](/graph/api/crosstenantaccesspolicyconfigurationdefault-resettosystemdefault)

[Get-DefaultEntraXTAP](Get-DefaultEntraXTAP.md)

[Set-DefaultEntraXTAP](Set-DefaultEntraXTAP.md)
