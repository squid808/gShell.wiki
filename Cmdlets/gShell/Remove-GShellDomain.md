# Remove-GShellDomain
## SYNOPSIS
Remove a domain's saved information from gShell.

## SYNTAX

```
Remove-GShellDomain [-Domain] <String> [-Force] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Remove a domain's saved information from gShell.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Remove-GShellDomain -Domain "example.com" -Force
```

This example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Domain
The domain whose saved authentication data is to be removed, ex.
contoso.com"

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
A switch to run the cmdlet without prompting

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: False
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

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Remove-GShellDomain)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

