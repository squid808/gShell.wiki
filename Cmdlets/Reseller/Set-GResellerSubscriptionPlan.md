# Set-GResellerSubscriptionPlan
## SYNOPSIS
Changes the plan of a subscription

## SYNTAX

```
Set-GResellerSubscriptionPlan [-CustomerId] <String> [-SubscriptionId] <String> [-PlanName] <PlanNameEnum>
 [-NumberOfSeats] <Int32> [-MaximumNumberOfSeats] <Int32> [[-PurchaseOrderId] <String>]
 [-LicensedNumberOfSeats] <Int32> [[-DealCode] <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Changes the plan of a subscription

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GResellerSubscriptionPlan -CustomerId $SomeCustomerIdString -SubscriptionId $SomeSubscriptionIdString -PlanName $SomePlanName -NumberOfSeats $SomeNumberOfSeatsInt -MaximumNumberOfSeats $SomeMaximumNumberOfSeatsInt -LicensedNumberOfSeats $SomeLicensedNumberOfSeatsInt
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

### -PlanName
Name of the plan to change to.

Possible values: ANNUAL_MONTHLY_PAY, ANNUAL_YEARLY_PAY, FLEXIBLE, TRIAL

```yaml
Type: PlanNameEnum
Parameter Sets: (All)
Aliases: 
Accepted values: ANNUAL_MONTHLY_PAY, ANNUAL_YEARLY_PAY, FLEXIBLE, TRIAL

Required: True
Position: 2
Default value: ANNUAL_MONTHLY_PAY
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
Position: 3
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
Position: 4
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -PurchaseOrderId
Purchase order id for your order tracking purposes.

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

### -LicensedNumberOfSeats
Read-only field containing the current number of licensed seats for FLEXIBLE Google-Apps subscriptions and secondary subscriptions such as Google-Vault and Drive-storage.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: True
Position: 6
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DealCode
External name of the deal code applicable for the subscription.
This field is optional.
If missing, the deal price plan won't be used.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 7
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
Id of the Customer

### System.String
Id of the subscription, which is unique for a customer

### gShell.Cmdlets.Reseller.Subscription.SetGResellerSubscriptionPlanCommand+PlanNameEnum
Name of the plan to change to.

### System.Int32
Number of seats to purchase.
This is applicable only for a commitment plan.

### System.Int32
Maximum number of seats that can be purchased.
This needs to be provided only for a non-commitment plan.
For a commitment plan it is decided by the contract.

### System.String
Purchase order id for your order tracking purposes.

### System.Int32
Read-only field containing the current number of licensed seats for FLEXIBLE Google-Apps subscriptions and secondary subscriptions such as Google-Vault and Drive-storage.

### System.String
External name of the deal code applicable for the subscription.
This field is optional.
If missing, the deal price plan won't be used.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Reseller API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GResellerSubscriptionPlan)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

