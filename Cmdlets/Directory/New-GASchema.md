# New-GASchema
## SYNOPSIS
Create schema.

## SYNTAX

```
New-GASchema [-CustomerId] <String> [-FieldCollection] <SchemaFieldCollection> [-Domain <String>] [-WhatIf]
 [-Confirm]
```

## DESCRIPTION
Create schema.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GASchema -CustomerId $SomeCustomerIdString -SchemaBody $SomeSchemaObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CustomerId
Immutable id of the Google Apps account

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

### -FieldCollection
{{Fill FieldCollection Description}}

```yaml
Type: SchemaFieldCollection
Parameter Sets: (All)
Aliases: 

Required: True
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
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
Immutable id of the Google Apps account

### gShell.Cmdlets.Directory.GASchema.SchemaFieldCollection

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GASchema)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

