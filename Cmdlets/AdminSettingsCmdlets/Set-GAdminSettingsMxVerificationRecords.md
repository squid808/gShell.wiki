# Set-GAdminSettingsMxVerificationRecords

### [<font color="darkred">Warning: The Admin Settings API is deprecated and is scheduled to be sunset on August 16, 2017.</font>](https://developers.google.com/admin-sdk/admin-settings/)

## SYNOPSIS
Confirm and test your domain's MX record configuration.

## SYNTAX

```
Set-GAdminSettingsMxVerificationRecords [-Verified] [-Domain <String>] [-WhatIf] [-Confirm]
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
The domain against which this cmdlet should run.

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

### -Confirm
{{Fill Confirm Description}}

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
{{Fill WhatIf Description}}

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

## INPUTS

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Admin Settings API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GAdminSettingsMxVerificationRecords)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

