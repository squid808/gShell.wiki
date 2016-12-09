## Deprectiation Notice: The Admin Settings API is deprecated and is scheduled to be sunset on August 16, 2017. See the following URL for more information: https://developers.google.com/admin-sdk/admin-settings/

# Set-GAdminSettingsMxVerificationRecords
## SYNOPSIS
Confirm and test your domain's MX record configuration.

## SYNTAX

```
Set-GAdminSettingsMxVerificationRecords [-Verified] [-Domain <String>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Confirm and test your domain's MX record configuration.
Use this operation to test your MX record edit and to reset the Google status of your MX record configuration.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GAdminSettingsMxVerificationRecords -Verified
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Verified
Sets the verified property's value to true.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: True
Position: 0
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Domain
The target domain for this admin settings cmdlet.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: 
Accept pipeline input: True (ByPropertyName)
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
The target domain for this admin settings cmdlet.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Admin Settings API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GAdminSettingsMxVerificationRecords)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

