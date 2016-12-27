# Invoke-GAChromeosdevice
## SYNOPSIS
Take action on Chrome OS Device

## SYNTAX

```
Invoke-GAChromeosdevice [-CustomerId] <String> [-ResourceId] <String> [-Action] <ChromeOsActionActionEnum>
 [[-DeprovisionReason] <ChromeOsActionDeprovisionReasonEnum>] [-StandardQueryParams <StandardQueryParameters>]
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Take action on Chrome OS Device

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>Invoke-GAChromeosdevice -CustomerId $SomeCustomerIdString -ResourceId $SomeResourceIdString -ChromeOsDeviceActionBody $SomeChromeOsDeviceActionObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CustomerId
Immutable id of the Google Apps account

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ResourceId
Immutable id of Chrome OS Device

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Action
Possible values: deprovision, disable, reenable

```yaml
Type: ChromeOsActionActionEnum
Parameter Sets: (All)
Aliases: 
Accepted values: deprovision, disable, reenable

Required: True
Position: 2
Default value: Deprovision
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DeprovisionReason
Only used when the action is deprovision.

Possible values: same_model_replacement, different_model_replacement, retiring_device

```yaml
Type: ChromeOsActionDeprovisionReasonEnum
Parameter Sets: (All)
Aliases: 
Accepted values: same_model_replacement, different_model_replacement, retiring_device

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
A Standard Query Parameters Object.

```yaml
Type: StandardQueryParameters
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

## INPUTS

### System.String
Immutable id of the Google Apps account

### System.String
Immutable id of Chrome OS Device

### gShell.Cmdlets.Directory.GAChromeosdevice.ChromeOsActionActionEnum

### gShell.Cmdlets.Directory.GAChromeosdevice.ChromeOsActionDeprovisionReasonEnum
Only used when the action is deprovision.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Invoke-GAChromeosdevice)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


