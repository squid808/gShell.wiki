# Set-GLicenseAssignment
## SYNOPSIS
Assign License.
This method supports Set semantics.

## SYNTAX

```
Set-GLicenseAssignment [-ProductId] <String> [-SkuId] <String> [-UserId] <String> [[-NewProductId] <String>]
 [[-NewSkuId] <String>] [[-NewUserId] <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Assign License.
This method supports Set semantics.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GLicenseAssignment -ProductId $SomeProductIdString -SkuId $SomeSkuIdString -UserId $SomeUserIdString -LicenseAssignmentBody $SomeLicenseAssignmentObj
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
Name for sku for which license would be revoked

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -UserId
email id or unique Id of the user

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -NewProductId
Name for product

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -NewSkuId
Name for sku for which license would be revoked

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -NewUserId
email id or unique Id of the user

```yaml
Type: String
Parameter Sets: (All)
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
Name for sku for which license would be revoked

### System.String
email id or unique Id of the user

### System.String
Name for product

### System.String
Name for sku for which license would be revoked

### System.String
email id or unique Id of the user

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Licensing API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GLicenseAssignment)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

