# Set-GShellSettings
## SYNOPSIS
Update one or more settings specific to gShell itself.

## SYNTAX

```
Set-GShellSettings [[-SerializedFileType] <SerializeTypes>] [[-AuthInfoPath] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Update one or more settings specific to gShell itself.
Currently you can change the file type that gShell will use when serializing the authentication information and the location where the authentication information is stored.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GShellSettings
```

This example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -SerializedFileType
The type of file gShell should save the serialization information in to.
Options are Bin or Json.

Possible values: Bin, Json

```yaml
Type: SerializeTypes
Parameter Sets: (All)
Aliases:
Accepted values: Bin, Json

Required: False
Position: 0
Default value:
Accept pipeline input: False
Accept wildcard characters: False
```

### -AuthInfoPath
The directory path for where gShell looks for the authentication information file.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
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
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GShellSettings)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)
