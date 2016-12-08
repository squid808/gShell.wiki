# New-GResellerSubscriptionTransferInfoDataObj
## SYNOPSIS
Creates a new Reseller API Subscription.TransferInfoData object.

## SYNTAX

```
New-GResellerSubscriptionTransferInfoDataObj [[-MinimumTransferableSeats] <Int32>]
 [[-TransferabilityExpirationTime] <Int64>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Subscription.TransferInfoData object which may be required as a parameter for some other Cmdlets in the Reseller API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Reseller.v1.Data.Subscription.TransferInfoData

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GResellerSubscriptionTransferInfoDataObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -MinimumTransferableSeats
Minimum number of seats listed in the transfer order for this product.
For example, if the customer has 20 users, the reseller cannot place a transfer order of 15 seats.
The minimum is 20 seats.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TransferabilityExpirationTime
Time when transfer token or intent to transfer will expire.

```yaml
Type: Int64
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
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

### System.Int32
Minimum number of seats listed in the transfer order for this product.
For example, if the customer has 20 users, the reseller cannot place a transfer order of 15 seats.
The minimum is 20 seats.

### System.Int64
Time when transfer token or intent to transfer will expire.

## OUTPUTS

### Google.Apis.Reseller.v1.Data.Subscription+TransferInfoData

## NOTES
Part of the gShell Project, relating to the Google Reseller API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GResellerSubscriptionTransferInfoDataObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

