# Remove-GAUser
## SYNOPSIS
Delete user

## SYNTAX

### UserKey (Default)
```
Remove-GAUser [-UserKey] <String> [-Force] [-Domain <String>] [-WhatIf] [-Confirm]
```

### GAUserObject
```
Remove-GAUser [-GAUserObject] <User> [-Force] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Delete user

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Remove-GAUser -UserKey $SomeUserKeyString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserKey
Email or immutable Id of the user

```yaml
Type: String
Parameter Sets: UserKey
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -GAUserObject
A Google Apps User object

```yaml
Type: User
Parameter Sets: GAUserObject
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -Force
A switch to run the cmdlet without prompting

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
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

### Google.Apis.admin.Directory.directory_v1.Data.User
A Google Apps User object

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Remove-GAUser)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

