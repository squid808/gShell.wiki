# Get-GAGroup
## SYNOPSIS
Retrieve Group

## SYNTAX

### OneUser (Default)
```
Get-GAGroup [[-UserName] <String>] [[-MaxResults] <Int32>] [-Domain <String>] [-WhatIf] [-Confirm]
```

### OneGroup
```
Get-GAGroup [-GroupName] <String> [-Domain <String>] [-WhatIf] [-Confirm]
```

### AllGroups
```
Get-GAGroup [-All] [[-MaxResults] <Int32>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Retrieve Group

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GAGroup -Email $SomeGroupNameString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GAGroup -All
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 3  ----------
```
PS C:\> Get-GAGroup -UserName $SomeUserNameString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -GroupName
Email or immutable Id of the group

```yaml
Type: String
Parameter Sets: OneGroup
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -All
A switch to list all results.

```yaml
Type: SwitchParameter
Parameter Sets: AllGroups
Aliases: 

Required: True
Position: 1
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserName
Email or immutable Id of the user if only those groups are to be listed, the given user is a member of.
If Id, it should match with id of user object

```yaml
Type: String
Parameter Sets: OneUser
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaxResults
Maximum number of results to return.
Default is 200

```yaml
Type: Int32
Parameter Sets: OneUser, AllGroups
Aliases: 

Required: False
Position: 3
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
Email or immutable Id of the group

### System.String
Email or immutable Id of the user if only those groups are to be listed, the given user is a member of.
If Id, it should match with id of user object

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GAGroup)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

