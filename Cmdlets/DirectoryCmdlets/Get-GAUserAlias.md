# Get-GAUserAlias
## SYNOPSIS
List all aliases for a user

## SYNTAX

### OneUser (Default)
```
Get-GAUserAlias [-UserKey] <String> [-Event] <EventEnum> [-Domain <String>] [-WhatIf] [-Confirm]
```

### AllUserAliases
```
Get-GAUserAlias [-All] [-ReturnGoogleAPIObjects] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
List all aliases for a user

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GAUserAlias -UserKey $SomeUserKeyString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserKey
Email or immutable Id of the user

```yaml
Type: String
Parameter Sets: OneUser
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -Event
Event on which subscription is intended (if subscribing)

Possible values: Add, Delete

```yaml
Type: EventEnum
Parameter Sets: OneUser
Aliases: 
Accepted values: Add, Delete

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -All
A switch to list all results

```yaml
Type: SwitchParameter
Parameter Sets: AllUserAliases
Aliases: 

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ReturnGoogleAPIObjects
{{Fill ReturnGoogleAPIObjects Description}}

```yaml
Type: SwitchParameter
Parameter Sets: AllUserAliases
Aliases: 

Required: False
Position: Named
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

### System.String
Email or immutable Id of the user

### Google.Apis.admin.Directory.directory_v1.UsersResource+AliasesResource+ListRequest+EventEnum
Event on which subscription is intended (if subscribing)

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GAUserAlias)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

