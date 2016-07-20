# Set-GResellerSubscriptionRenewal
## SYNOPSIS
Changes the renewal settings of a subscription

## SYNTAX

```
Set-GResellerSubscriptionRenewal [-CustomerId] <String> [-SubscriptionId] <String>
 [-RenewalType] <RenewalTypeEnum> [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Changes the renewal settings of a subscription

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GResellerSubscriptionRenewal -CustomerId $SomeCustomerIdString -SubscriptionId $SomeSubscriptionIdString -RenewalSettingsBody $SomeRenewalSettingsObj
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

### -RenewalType
Subscription renewal settings.

Possible values: AUTO_RENEW_MONTHLY_PAY, AUTO_RENEW_YEARLY_PAY, CANCEL, RENEW_CURRENT_USERS_MONTHLY_PAY, RENEW_CURRENT_USERS_YEARLY_PAY, SWITCH_TO_PAY_AS_YOU_GO

```yaml
Type: RenewalTypeEnum
Parameter Sets: (All)
Aliases: 
Accepted values: AUTO_RENEW_MONTHLY_PAY, AUTO_RENEW_YEARLY_PAY, CANCEL, RENEW_CURRENT_USERS_MONTHLY_PAY, RENEW_CURRENT_USERS_YEARLY_PAY, SWITCH_TO_PAY_AS_YOU_GO

Required: True
Position: 2
Default value: AUTO_RENEW_MONTHLY_PAY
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
Id of the Customer

### System.String
Id of the subscription, which is unique for a customer

### gShell.Cmdlets.Reseller.Subscription.SetGResellerSubscriptionRenewalCommand+RenewalTypeEnum
Subscription renewal settings.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Reseller API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GResellerSubscriptionRenewal)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

