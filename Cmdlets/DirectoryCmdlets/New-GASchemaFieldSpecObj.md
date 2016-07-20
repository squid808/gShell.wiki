# New-GASchemaFieldSpecObj
## SYNOPSIS
Creates a new Directory API SchemaFieldSpec object.

## SYNTAX

```
New-GASchemaFieldSpecObj [[-FieldId] <String>] [[-FieldName] <String>] [[-FieldType] <String>]
 [[-Indexed] <Boolean>] [[-MultiValued] <Boolean>] [[-NumericIndexingSpec] <NumericIndexingSpecData>]
 [[-ReadAccessType] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a SchemaFieldSpec object which may be required as a parameter for some other Cmdlets in the Directory API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.admin.Directory.directory_v1.Data.SchemaFieldSpec

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GASchemaFieldSpecObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -FieldId
Unique identifier of Field (Read-only)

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

### -FieldName
Name of the field.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -FieldType
Type of the field.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Indexed
Boolean specifying whether the field is indexed or not.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MultiValued
Boolean specifying whether this is a multi-valued field or not.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -NumericIndexingSpec
Indexing spec for a numeric field.
By default, only exact match queries will be supported for numeric fields.
Setting the numericIndexingSpec allows range queries to be supported.

```yaml
Type: NumericIndexingSpecData
Parameter Sets: (All)
Aliases: 

Required: False
Position: 5
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ReadAccessType
Read ACLs on the field specifying who can view values of this field.
Valid values are "ALL_DOMAIN_USERS" and "ADMINS_AND_SELF".

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 6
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
Unique identifier of Field (Read-only)

### System.String
Name of the field.

### System.String
Type of the field.

### System.Boolean
Boolean specifying whether the field is indexed or not.

### System.Boolean
Boolean specifying whether this is a multi-valued field or not.

### Google.Apis.admin.Directory.directory_v1.Data.SchemaFieldSpec+NumericIndexingSpecData
Indexing spec for a numeric field.
By default, only exact match queries will be supported for numeric fields.
Setting the numericIndexingSpec allows range queries to be supported.

### System.String
Read ACLs on the field specifying who can view values of this field.
Valid values are "ALL_DOMAIN_USERS" and "ADMINS_AND_SELF".

## OUTPUTS

### Google.Apis.admin.Directory.directory_v1.Data.SchemaFieldSpec

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GASchemaFieldSpecObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

