# New-GASchemaObj
## SYNOPSIS
Creates a new Directory API Schema object.

## SYNTAX

```
New-GASchemaObj
 [[-Fields] <System.Collections.Generic.IList`1[Google.Apis.admin.Directory.directory_v1.Data.SchemaFieldSpec]>]
 [[-SchemaId] <String>] [[-SchemaName] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Schema object which may be required as a parameter for some other Cmdlets in the Directory API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.admin.Directory.directory_v1.Data.Schema

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GASchemaObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Fields
Fields of Schema

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.admin.Directory.directory_v1.Data.SchemaFieldSpec]
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SchemaId
Unique identifier of Schema (Read-only)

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

### -SchemaName
Schema name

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

### System.Collections.Generic.IList`1[[Google.Apis.admin.Directory.directory_v1.Data.SchemaFieldSpec, gShell, Version=0.0.9.0, Culture=neutral, PublicKeyToken=null]]
Fields of Schema

### System.String
Unique identifier of Schema (Read-only)

### System.String
Schema name

## OUTPUTS

### Google.Apis.admin.Directory.directory_v1.Data.Schema

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GASchemaObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

