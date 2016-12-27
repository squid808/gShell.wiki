# Get-GASchema
## SYNOPSIS
Retrieve schema

## SYNTAX

### One (Default)
```
Get-GASchema [[-CustomerId] <String>] [-SchemaKey] <String> [-StandardQueryParams <StandardQueryParameters>]
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### List
```
Get-GASchema [[-CustomerId] <String>] [-All] [-StandardQueryParams <StandardQueryParameters>]
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Retrieve schema

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GASchema -CustomerId $SomeCustomerIdString -SchemaKey $SomeSchemaKeyString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GASchema -CustomerId $SomeCustomerIdString -All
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

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SchemaKey
Name or immutable Id of the schema

```yaml
Type: String
Parameter Sets: One
Aliases: 

Required: True
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -All
A switch to list all results.

```yaml
Type: SwitchParameter
Parameter Sets: List
Aliases: 

Required: False
Position: 3
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -StandardQueryParams
A Standard Query Parameters Object.

```yaml
Type: StandardQueryParameters
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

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

## INPUTS

### System.String
Immutable id of the Google Apps account

### System.String
Name or immutable Id of the schema

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GASchema)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


