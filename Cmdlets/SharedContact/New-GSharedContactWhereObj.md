# New-GSharedContactWhereObj
## SYNOPSIS
Create a new shared contact where object.

## SYNTAX

```
New-GSharedContactWhereObj [[-Label] <String>] [[-Rel] <WhereRelEnum>] [[-ValueString] <String>]
 [[-EntryLink] <EntryLink>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Create a new shared contact where object.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GSharedContactWhereObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Label
Specifies a user-readable label to distinguish this location from other locations.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rel
Specifies the relationship between the containing entity and the contained location.

Possible values: event, alternate, parking

```yaml
Type: WhereRelEnum
Parameter Sets: (All)
Aliases: 
Accepted values: event, alternate, parking

Required: False
Position: 1
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -ValueString
A simple string value that can be used as a representation of this location.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -EntryLink
Entry representing location details.
This entry should implement the Contact kind.

```yaml
Type: EntryLink
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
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

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Shared Contacts API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GSharedContactWhereObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

