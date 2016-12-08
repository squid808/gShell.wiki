# Get-GDiscoveryRestData
## SYNOPSIS
Retrieve the description of a particular version of an api.

## SYNTAX

```
Get-GDiscoveryRestData [-Api] <String> [-Version] <String> [-WhatIf] [-Confirm]
```

## DESCRIPTION
Retrieve the description of a particular version of an api.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GDiscoveryRestData -Api $SomeApiString -Version $SomeVersionString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Api
The name of the API.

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

### -Version
The version of the API.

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
The name of the API.

### System.String
The version of the API.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Discovery API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GDiscoveryRestData)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

