# New-GAUserImObj
## SYNOPSIS
Creates a new Directory API UserIm object.

## SYNTAX

```
New-GAUserImObj [[-CustomProtocol] <String>] [[-CustomType] <String>] [[-Im] <String>] [[-Primary] <Boolean>]
 [[-Protocol] <String>] [[-Type] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a UserIm object which may be required as a parameter for some other Cmdlets in the Directory API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.admin.Directory.directory_v1.Data.UserIm

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GAUserImObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CustomProtocol
Custom protocol.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CustomType
Custom type.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Im
Instant messenger id.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Primary
If this is user's primary im.
Only one entry could be marked as primary.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Protocol
Protocol used in the instant messenger.
It should be one of the values from ImProtocolTypes map.
Similar to type, it can take a CUSTOM value and specify the custom name in customProtocol field.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Type
Each entry can have a type which indicates standard types of that entry.
For example instant messengers could be of home, work etc.
In addition to the standard type, an entry can have a custom type and can take any value.
Such types should have the CUSTOM value as type and also have a customType value.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 5
Default value: 
Accept pipeline input: True (ByPropertyName)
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
Custom protocol.

### System.String
Custom type.

### System.String
Instant messenger id.

### System.Boolean
If this is user's primary im.
Only one entry could be marked as primary.

### System.String
Protocol used in the instant messenger.
It should be one of the values from ImProtocolTypes map.
Similar to type, it can take a CUSTOM value and specify the custom name in customProtocol field.

### System.String
Each entry can have a type which indicates standard types of that entry.
For example instant messengers could be of home, work etc.
In addition to the standard type, an entry can have a custom type and can take any value.
Such types should have the CUSTOM value as type and also have a customType value.

## OUTPUTS

### Google.Apis.admin.Directory.directory_v1.Data.UserIm

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GAUserImObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

