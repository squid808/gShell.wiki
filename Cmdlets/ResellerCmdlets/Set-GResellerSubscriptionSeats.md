# Set-GResellerSubscriptionSeats
## SYNOPSIS
Changes the seats configuration of a subscription

## SYNTAX

```
Set-GResellerSubscriptionSeats [-CustomerId] <String> [-SubscriptionId] <String> [-NumberOfSeats] <Int32>
 [-MaximumNumberOfSeats] <Int32> [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Changes the seats configuration of a subscription

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GResellerSubscriptionSeats -CustomerId $SomeCustomerIdString -SubscriptionId $SomeSubscriptionIdString -NumberOfSeats $SomeNumberOfSeatsInt -MaximumNumberOfSeats $SomeMaximumNumberOfSeatsInt
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CustomerId
Id of the Customer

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

### -SubscriptionId
Id of the subscription, which is unique for a customer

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

### -NumberOfSeats
Number of seats to purchase.
This is applicable only for a commitment plan.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: True
Position: 2
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaximumNumberOfSeats
Maximum number of seats that can be purchased.
This needs to be provided only for a non-commitment plan.
For a commitment plan it is decided by the contract.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: True
Position: 2
Default value: 0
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
Id of the Customer

### System.String
Id of the subscription, which is unique for a customer

### System.Int32
Number of seats to purchase.
This is applicable only for a commitment plan.

### System.Int32
Maximum number of seats that can be purchased.
This needs to be provided only for a non-commitment plan.
For a commitment plan it is decided by the contract.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Reseller API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GResellerSubscriptionSeats)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

