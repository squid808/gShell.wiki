# Restore-GAUser
## SYNOPSIS
Undelete a deleted user

## SYNTAX

```
Restore-GAUser [-UserID] <String> [[-OrgUnitPath] <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Undelete a deleted user

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Restore-GAUser -UserKey $SomeUserKeyString -UserUndeleteBody $SomeUserUndeleteObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserID
Email or immutable Id of the user.
If Id, it should match with id of user object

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

### -OrgUnitPath
OrgUnit of User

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
Email or immutable Id of the user.
If Id, it should match with id of user object

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Restore-GAUser)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

