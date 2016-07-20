# Get-GDiscoveryList
## SYNOPSIS
Retrieve the list of APIs supported at this endpoint.

## SYNTAX

```
Get-GDiscoveryList [[-Name] <String>] [-Preferred] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Retrieve the list of APIs supported at this endpoint.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GDiscoveryList
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Name
Only include APIs with the given name.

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

### -Preferred
Return only the preferred version of an API.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: False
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
Only include APIs with the given name.

### System.Management.Automation.SwitchParameter
Return only the preferred version of an API.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Discovery API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GDiscoveryList)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

