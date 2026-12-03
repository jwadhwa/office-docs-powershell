---
external help file: Microsoft.M365Xtap-help.xml
Module Name: Microsoft.M365Xtap
online version: https://learn.microsoft.com/powershell/module/microsoft.m365xtap/new-partnerm365xtapcapability
title: New-PartnerM365XTAPCapability
description: "Creates a new Microsoft 365 capability entry on a Cross-Tenant Access Policy partner configuration."
schema: 2.0.0
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# New-PartnerM365XTAPCapability

## SYNOPSIS

Creates a new Microsoft 365 capability entry on a Cross-Tenant Access Policy partner configuration.

## SYNTAX

```text
New-PartnerM365XTAPCapability
    -PartnerTenantId <Guid>
    -CapabilityId <String>
    -IsAllowed <Boolean>
    [-IncludedUsers <String[]>]
    [-ExcludedUsers <String[]>]
    [-IncludedGroups <String[]>]
    [-ExcludedGroups <String[]>]
    [-ApiVersion <String>]
    [-WhatIf]
    [-Confirm]
    [<CommonParameters>]
```

## DESCRIPTION

Creates a new Microsoft 365 capability entry under a partner XTAP configuration. Microsoft 365 capabilities provide per-feature inbound access control for features such as calendar sharing, MailTips, and profile cards.
CapabilityId identifies the capability. IsAllowed controls whether inbound access is allowed or blocked. The IncludedUsers, IncludedGroups, ExcludedUsers, and ExcludedGroups parameters define the resource scope.

The source reference lists the following capability IDs:

| **CapabilityId** |
| --- |
| `crossTenantCalendarAvailabilityBasic` |
| `crossTenantCalendarAvailabilityLimitedDetails` |
| `crossTenantCalendarSharingFreeBusyDetail` |
| `crossTenantCalendarSharingFreeBusyReviewer` |
| `crossTenantCalendarSharingFreeBusySimple` |
| `crossTenantMailTipsAll` |
| `crossTenantMailTipsLimited` |
| `crossTenantMigration` |
| `crossTenantOpenProfileCard` |
| `crossTenantPlacesDeskBooking` |
| `crossTenantPlacesRoomBooking` |
| `anonymouscrossTenantCalendarSharingFreeBusyDetail` |
| `anonymousCalendarSharingFreeBusyReviewer` |
| `anonymousCalendarSharingFreeBusySimple` |

## EXAMPLES

### Example 1: Allow basic calendar availability for all users

```powershell
New-PartnerM365XTAPCapability `
    -PartnerTenantId  "<partner-tenant-id>" `
    -CapabilityId    "crossTenantCalendarAvailabilityBasic" `
    -IsAllowed       $true `
    -IncludedUsers   "All"
```

### Example 2: Allow free/busy detail sharing for specific users, exclude a group

```powershell
New-PartnerM365XTAPCapability `
    -PartnerTenantId "<partner-tenant-id>" `
    -CapabilityId "crossTenantCalendarSharingFreeBusyDetail" `
    -IsAllowed $true `
    -IncludedUsers "<user-object-id-1>","<user-object-id-2>" `
    -ExcludedGroups "<group-object-id>"
```

### Example 3: Block all inbound MailTips

```powershell
New-PartnerM365XTAPCapability `
    -PartnerTenantId "<partner-tenant-id>" `
    -CapabilityId "crossTenantMailTipsAll" `
    -IsAllowed $false `
    -IncludedUsers "All"
```

### Example 4: Allow open profile card for a specific group

```powershell
New-PartnerM365XTAPCapability `
    -PartnerTenantId "<partner-tenant-id>" `
    -CapabilityId "crossTenantOpenProfileCard" `
    -IsAllowed $true `
    -IncludedGroups "<group-object-id>"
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

PSCustomObject with:
- PartnerTenantId
- CapabilityId
- LastModifiedDateTime
- IsAllowed
- IncludedUsers
- IncludedGroups
- ExcludedUsers
- ExcludedGroups

## NOTES

- The Graph API m365CapabilityBase model supports inbound access only; there is no outbound capability control.
- CapabilityId is the resource key. Calling this cmdlet twice with the same CapabilityId creates a conflict. Use Set-PartnerM365XTAPCapability to modify an existing entry.

## RELATED LINKS

[Microsoft.M365Xtap module](Microsoft.M365Xtap.md)

[Create a Microsoft 365 capability for a partner using Microsoft Graph](/graph/api/crosstenantaccesspolicyconfigurationpartner-post-m365capabilities?view=graph-rest-beta&preserve-view=true)

[Get-PartnerM365XTAPCapability](Get-PartnerM365XTAPCapability.md)

[Set-PartnerM365XTAPCapability](Set-PartnerM365XTAPCapability.md)

[Remove-PartnerM365XTAPCapability](Remove-PartnerM365XTAPCapability.md)
