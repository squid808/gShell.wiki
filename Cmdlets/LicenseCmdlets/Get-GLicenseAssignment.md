# Get-GLicenseAssignment
## SYNOPSIS
Get license assignment of a particular product and sku for a user

## SYNTAX

### one (Default)
```
Get-GLicenseAssignment [-ProductId] <String> [-SkuId] <String> [-UserId] <String> [-Domain <String>] [-WhatIf]
 [-Confirm]
```

### sku
```
Get-GLicenseAssignment [-ProductId] <String> [-SkuId] <String> [-CustomerId] <String> [-ListForProductAndSku]
 [[-MaxResults] <Int32>] [-Domain <String>] [-WhatIf] [-Confirm]
```

### product
```
Get-GLicenseAssignment [-ProductId] <String> [-ListForProduct] [-CustomerId] <String> [[-MaxResults] <Int32>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Get license assignment of a particular product and sku for a user

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GLicenseAssignment -ProductId $SomeProductIdString -SkuId $SomeSkuIdString -UserId $SomeUserIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GLicenseAssignment -ListForProduct -ProductId $SomeProductIdString -CustomerId $SomeCustomerIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 3  ----------
```
PS C:\> Get-GLicenseAssignment -ListForProductAndSku -ProductId $SomeProductIdString -SkuId $SomeSkuIdString -CustomerId $SomeCustomerIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -ProductId
Name for product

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

### -SkuId
Name for sku

```yaml
Type: String
Parameter Sets: one, sku
Aliases: 

Required: True
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -UserId
email id or unique Id of the user

```yaml
Type: String
Parameter Sets: one
Aliases: 

Required: True
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ListForProduct
List license assignments for given product of the customer.

```yaml
Type: SwitchParameter
Parameter Sets: product
Aliases: 

Required: True
Position: 0
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -CustomerId
CustomerId represents the customer for whom licenseassignments are queried

```yaml
Type: String
Parameter Sets: sku, product
Aliases: 

Required: True
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ListForProductAndSku
List license assignments for given product and sku of the customer.

```yaml
Type: SwitchParameter
Parameter Sets: sku
Aliases: 

Required: True
Position: 0
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -MaxResults
Maximum number of campaigns to return at one time.
Must be positive.
Optional.
Default value is 100.

```yaml
Type: Int32
Parameter Sets: sku, product
Aliases: 

Required: False
Position: 5
Default value: 
Accept pipeline input: True (ByPropertyName)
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
Name for product

### System.String
Name for sku

### System.String
email id or unique Id of the user

### System.String
CustomerId represents the customer for whom licenseassignments are queried

### System.Int32
Maximum number of campaigns to return at one time.
Must be positive.
Optional.
Default value is 100.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Licensing API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GLicenseAssignment)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

