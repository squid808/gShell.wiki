# Get-GSharedContact
## SYNOPSIS
Retrieve one or all shared contacts.

## SYNTAX

### all (Default)
```
Get-GSharedContact [-All] [[-ShowDeleted] <Boolean>] [[-MaxResults] <Int32>] [-Domain <String>] [-WhatIf]
 [-Confirm]
```

### one
```
Get-GSharedContact [-Id] <String> [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Retrieve one or all shared contacts.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GSharedContact -Id $SomeIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GSharedContact -All
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Id
The id uri for a shared contact, e.g.
https://www.google.com/m8/feeds/contacts/example.com/base/c9012de

```yaml
Type: String
Parameter Sets: one
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -All
A switch to list all results.

```yaml
Type: SwitchParameter
Parameter Sets: all
Aliases: 

Required: True
Position: 0
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ShowDeleted
Include deleted contacts.

```yaml
Type: Boolean
Parameter Sets: all
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -MaxResults
The maximum results to retrieve.

```yaml
Type: Int32
Parameter Sets: all
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Domain
{{Fill Domain Description}}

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

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Shared Contacts API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GSharedContact)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

