# Get-GAVerificationCode
## SYNOPSIS
Returns the current set of valid backup verification codes for the specified user.

## SYNTAX

```
Get-GAVerificationCode [-UserKey] <String> [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Returns the current set of valid backup verification codes for the specified user.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GAVerificationCode -UserKey $SomeUserKeyString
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

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GAVerificationCode)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

