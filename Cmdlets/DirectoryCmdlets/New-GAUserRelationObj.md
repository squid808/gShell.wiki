# New-GAUserRelationObj
## SYNOPSIS
Creates a new Directory API UserRelation object.

## SYNTAX

```
New-GAUserRelationObj [[-CustomType] <String>] [[-Type] <String>] [[-Value] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a UserRelation object which may be required as a parameter for some other Cmdlets in the Directory API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.admin.Directory.directory_v1.Data.UserRelation

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GAUserRelationObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CustomType
Custom Type.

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

### -Type
The relation of the user.
Some of the possible values are mother, father, sister, brother, manager, assistant, partner.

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

### -Value
The name of the relation.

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
Custom Type.

### System.String
The relation of the user.
Some of the possible values are mother, father, sister, brother, manager, assistant, partner.

### System.String
The name of the relation.

## OUTPUTS

### Google.Apis.admin.Directory.directory_v1.Data.UserRelation

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GAUserRelationObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

