---
Module Name: Microsoft.M365Xtap
Locale: en-US
title: Microsoft.M365Xtap
description: Reference for Microsoft.M365Xtap custom PowerShell cmdlets.
ms.date: 12/03/2026
ms.topic: reference
ms.service: m365xtap-powershell
---

# Microsoft.M365Xtap Module

## Description

The Microsoft.M365Xtap module provides custom PowerShell cmdlets for Microsoft 365 cross-tenant access policy partner and default settings, including Microsoft 365 capabilities.

For installation, authentication, and policy scope guidance, see [Microsoft 365 cross-tenant access PowerShell](/powershell/m365xtap-powershell/).

## Microsoft.M365Xtap Cmdlets

### [New-PartnerEntraXTAP](New-PartnerEntraXTAP.md)

Creates a cross-tenant access policy configuration for a partner organization.

### [Get-PartnerEntraXTAP](Get-PartnerEntraXTAP.md)

Gets partner Cross-Tenant Access Policy configurations scoped to M365 Collaboration and App Service Connect settings.

### [Set-PartnerEntraXTAP](Set-PartnerEntraXTAP.md)

Updates an existing Cross-Tenant Access Policy partner configuration for M365 Collaboration (inbound/outbound) or App Service Connect (inbound) settings.

### [Remove-PartnerEntraXTAP](Remove-PartnerEntraXTAP.md)

Removes a Cross-Tenant Access Policy partner configuration.

### [Get-DefaultEntraXTAP](Get-DefaultEntraXTAP.md)

Gets the tenant-wide default Cross-Tenant Access Policy configuration, scoped to M365 Collaboration and App Service Connect settings.

### [Set-DefaultEntraXTAP](Set-DefaultEntraXTAP.md)

Updates the tenant-wide default Cross-Tenant Access Policy configuration for M365 Collaboration or App Service Connect settings.

### [Reset-DefaultEntraXTAP](Reset-DefaultEntraXTAP.md)

Reset any changes made to the default configuration in a cross-tenant access policy back to the system default.

### [New-PartnerM365XTAPCapability](New-PartnerM365XTAPCapability.md)

Creates a new Microsoft 365 capability entry on a Cross-Tenant Access Policy partner configuration.

### [Get-PartnerM365XTAPCapability](Get-PartnerM365XTAPCapability.md)

Gets Microsoft 365 capability entries from a Cross-Tenant Access Policy partner configuration.

### [Set-PartnerM365XTAPCapability](Set-PartnerM365XTAPCapability.md)

Updates an existing M365 capability entry on a Cross-Tenant Access Policy partner configuration.

### [Remove-PartnerM365XTAPCapability](Remove-PartnerM365XTAPCapability.md)

Removes an M365 capability entry from a Cross-Tenant Access Policy partner configuration.

### [New-DefaultM365XTAPCapability](New-DefaultM365XTAPCapability.md)

Creates a new Microsoft 365 capability entry on the tenant-wide default Cross-Tenant Access Policy configuration.

### [Get-DefaultM365XTAPCapability](Get-DefaultM365XTAPCapability.md)

Gets one or all M365 capability entries from the tenant-wide default Cross-Tenant Access Policy configuration.

### [Set-DefaultM365XTAPCapability](Set-DefaultM365XTAPCapability.md)

Updates an existing M365 capability entry on the tenant-wide default Cross-Tenant Access Policy configuration.
