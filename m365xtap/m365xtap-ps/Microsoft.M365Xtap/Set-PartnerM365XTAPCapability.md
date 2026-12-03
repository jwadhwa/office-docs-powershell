---
external help file: Microsoft.M365Xtap-help.xml
Module Name: Microsoft.M365Xtap
online version: https://learn.microsoft.com/powershell/module/microsoft.m365xtap/set-partnerm365xtapcapability
title: Set-PartnerM365XTAPCapability
description: "Updates an existing M365 capability entry on a Cross-Tenant Access Policy partner configuration."
schema: 2.0.0
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# Set-PartnerM365XTAPCapability

## SYNOPSIS

Updates an existing M365 capability entry on a Cross-Tenant Access Policy partner configuration.

## SYNTAX

```text
Set-PartnerM365XTAPCapability
    -PartnerTenantId <Guid>
    -CapabilityId <String>
    -IsAllowed <Boolean>
    [-IncludedUsers <String[]>]
    [-ExcludedUsers <String[]>]
    [-IncludedGroups <String[]>]
    [-ExcludedGroups <String[]>]
    [-PassThru]
    [-ApiVersion <String>]
    [-WhatIf]
    [-Confirm]
    [<CommonParameters>]
```

## DESCRIPTION

Updates an existing M365 capability entry on a partner XTAP configuration.  Specify the capability, access setting, and resource scope to update.

## EXAMPLES

### Example 1: Update calendar availability to allow all users

```powershell
Set-PartnerM365XTAPCapability `
    -PartnerTenantId "<partner-tenant-id>" `
    -CapabilityId "crossTenantCalendarAvailabilityBasic" `
    -IsAllowed $true `
    -IncludedUsers "All"
```

### Example 2: Update MailTips with an included group and excluded user

```powershell
Set-PartnerM365XTAPCapability `
    -PartnerTenantId "<partner-tenant-id>" `
    -CapabilityId "crossTenantMailTipsAll" `
    -IsAllowed $true `
    -IncludedGroups "<group-object-id>" `
    -ExcludedUsers "<user-object-id>"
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

The OData type discriminator and key. See the capability list in [New-PartnerM365XTAPCapability](New-PartnerM365XTAPCapability.md). Confirm that the capability supports the selected policy scope and API version.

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

### -IsAllowed

Whether inbound access is allowed ($true) or blocked ($false).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludedUsers

The user object IDs in your tenant to include from the inbound resource scope, or the special value "All". These IDs identify resources in your tenant, not users in the partner tenant.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ExcludedUsers

The user object IDs in your tenant to exclude from the inbound resource scope, or the special value "All". These IDs identify resources in your tenant, not users in the partner tenant.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludedGroups

The group object IDs in your tenant to include from the inbound resource scope, or the special value "All". These IDs identify resources in your tenant, not users in the partner tenant.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ExcludedGroups

The group object IDs in your tenant to exclude from the inbound resource scope, or the special value "All". These IDs identify resources in your tenant, not users in the partner tenant.

```yaml
Type: String[]
Parameter Sets: (All)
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

### CommonParameters

This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## INPUTS

### None

This cmdlet does not accept pipeline input.

## OUTPUTS

### System.Management.Automation.PSCustomObject

The updated object is returned only when **-PassThru** is specified.

For the returned properties, see [Get-PartnerM365XTAPCapability](Get-PartnerM365XTAPCapability.md).

## NOTES

Connect to Microsoft Graph before running this cmdlet. For installation, authentication, and policy scope guidance, see [Microsoft 365 cross-tenant access PowerShell](/powershell/m365xtap-powershell/).

## RELATED LINKS

[Microsoft.M365Xtap module](Microsoft.M365Xtap.md)

[New-PartnerM365XTAPCapability](New-PartnerM365XTAPCapability.md)

[Get-PartnerM365XTAPCapability](Get-PartnerM365XTAPCapability.md)

[Remove-PartnerM365XTAPCapability](Remove-PartnerM365XTAPCapability.md)
