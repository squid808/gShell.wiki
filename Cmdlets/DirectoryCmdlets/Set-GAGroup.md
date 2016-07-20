# Set-GAGroup
## SYNOPSIS
Update Group.
This method supports patch semantics.

## SYNTAX

```
Set-GAGroup [-GroupName] <String> [[-NewDescription] <String>] [[-NewName] <String>]
 [[-NewEmailAddress] <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Update Group.
This method supports patch semantics.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GAGroup -GroupKey $SomeGroupKeyString -GroupBody $SomeGroupObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -GroupName
Email or immutable Id of the group.
If Id, it should match with id of group object

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -NewDescription
Description of the group

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -NewName
Group name

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -NewEmailAddress
Email of Group

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
Default value: 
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

### System.String
Email or immutable Id of the group.
If Id, it should match with id of group object

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GAGroup)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

