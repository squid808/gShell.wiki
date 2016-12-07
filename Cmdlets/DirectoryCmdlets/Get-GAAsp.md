# Get-GAAsp
## SYNOPSIS
Get information about an ASP(s) issued by a user.

## SYNTAX

### One (Default)
```
Get-GAAsp [-UserKey] <String> [-CodeId] <Int32> [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### List
```
Get-GAAsp [-UserKey] <String> [-All] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Get information about an ASP(s) issued by a user.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>Get-GAAsp -UserKey $SomeUserKeyString -CodeId $SomeCodeId
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\>Get-GAAsp -UserKey $SomeUserKeyString -All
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

### -CodeId
The unique ID of the ASP.

```yaml
Type: Int32
Parameter Sets: One
Aliases: 

Required: True
Position: 2
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -All
A switch to list all results.

```yaml
Type: SwitchParameter
Parameter Sets: List
Aliases: 

Required: True
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -GAuthId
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

### System.Int32
The unique ID of the ASP.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GAAsp)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

