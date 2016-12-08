# Remove-GAToken
## SYNOPSIS
Delete all access tokens issued by a user for an application.

## SYNTAX

```
Remove-GAToken [-UserKey] <String> [-ClientId] <String> [-Force] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Delete all access tokens issued by a user for an application.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Remove-GAToken -UserKey $SomeUserKeyString -ClientId $SomeClientIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserKey
Identifies the user in the API request.
The value can be the user's primary email address, alias email address, or unique user ID.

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

### -ClientId
The Client ID of the application the token is issued to.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Force
A switch to run the cmdlet without prompting.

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
Identifies the user in the API request.
The value can be the user's primary email address, alias email address, or unique user ID.

### System.String
The Client ID of the application the token is issued to.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Remove-GAToken)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

