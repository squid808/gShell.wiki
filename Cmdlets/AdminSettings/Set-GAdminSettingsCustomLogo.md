# Set-GAdminSettingsCustomLogo

### [<font color="darkred">Warning: The Admin Settings API is deprecated and is scheduled to be sunset on August 16, 2017.</font>](https://developers.google.com/admin-sdk/admin-settings/)

## SYNOPSIS
Change the domain's logo.

## SYNTAX

```
Set-GAdminSettingsCustomLogo [-Path] <String> [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Change the domain's logo.
The image file type can be in JPEG, PNG, or a GIF format.
The recommended size is 143 x 59 pixels and the file should be smaller than 20Kb.
When using custom logos, remember to stay within the Google Terms of Service.
Refrain from using the Google logo, Gmail logo, or any other Google logos.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GAdminSettingsCustomLogo -Path $SomeFilePath
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Path
The path to the new logo file.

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

### System.String
The path to the new logo file.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Admin Settings API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GAdminSettingsCustomLogo)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

