# New-GASchemaField
## SYNOPSIS

## SYNTAX

### New (Default)
```
New-GASchemaField [-FieldName] <String> [-FieldType] <SchemaFieldType> [[-Indexed] <Boolean>]
 [[-MultiValued] <Boolean>] [[-MinValue] <Double>] [[-MaxValue] <Double>]
 [[-ReadAccessType] <SchemaFieldReadAccessType>] [-WhatIf] [-Confirm]
```

### Google
```
New-GASchemaField [-SchemaFieldSpec] <SchemaFieldSpec> [-WhatIf] [-Confirm]
```

## DESCRIPTION
{{Fill in the Description}}

## EXAMPLES

### Example 1
```
PS C:\>  {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -FieldName
{{Fill FieldName Description}}

```yaml
Type: String
Parameter Sets: New
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -FieldType
Possible values: STRING, INT64, BOOL, DOUBLE, EMAIL, PHONE, DATE

```yaml
Type: SchemaFieldType
Parameter Sets: New
Aliases: 
Accepted values: STRING, INT64, BOOL, DOUBLE, EMAIL, PHONE, DATE

Required: True
Position: 1
Default value: STRING
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Indexed
{{Fill Indexed Description}}

```yaml
Type: Boolean
Parameter Sets: New
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MultiValued
{{Fill MultiValued Description}}

```yaml
Type: Boolean
Parameter Sets: New
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MinValue
{{Fill MinValue Description}}

```yaml
Type: Double
Parameter Sets: New
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaxValue
{{Fill MaxValue Description}}

```yaml
Type: Double
Parameter Sets: New
Aliases: 

Required: False
Position: 5
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ReadAccessType
Possible values: ALL_DOMAIN_USERS, ADMINS_AND_SELF

```yaml
Type: SchemaFieldReadAccessType
Parameter Sets: New
Aliases: 
Accepted values: ALL_DOMAIN_USERS, ADMINS_AND_SELF

Required: False
Position: 6
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SchemaFieldSpec
{{Fill SchemaFieldSpec Description}}

```yaml
Type: SchemaFieldSpec
Parameter Sets: Google
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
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

### gShell.Cmdlets.Directory.GASchema.SchemaField+SchemaFieldType

### System.Boolean

### System.Boolean

### System.Double

### System.Double

### gShell.Cmdlets.Directory.GASchema.SchemaField+SchemaFieldReadAccessType

### Google.Apis.admin.Directory.directory_v1.Data.SchemaFieldSpec

## OUTPUTS

## NOTES

## RELATED LINKS

