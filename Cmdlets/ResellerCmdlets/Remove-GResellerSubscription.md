# Remove-GResellerSubscription
## SYNOPSIS
Cancels/Downgrades a subscription.

## SYNTAX

```
Remove-GResellerSubscription [-CustomerId] <String> [-SubscriptionId] <String>
 [-DeletionType] <DeletionTypeEnum> [-Force] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Cancels/Downgrades a subscription.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Remove-GResellerSubscription -CustomerId $SomeCustomerIdString -SubscriptionId $SomeSubscriptionIdString -DeletionType Cancel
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

### -DeletionType
Whether the subscription is to be fully cancelled or downgraded

Possible values: Cancel, Downgrade, Suspend, TransferToDirect

```yaml
Type: DeletionTypeEnum
Parameter Sets: (All)
Aliases: 
Accepted values: Cancel, Downgrade, Suspend, TransferToDirect

Required: True
Position: 2
Default value: Cancel
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Force
A switch to run the cmdlet without prompting

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: False
Accept pipeline input: False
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

### Google.Apis.Reseller.v1.SubscriptionsResource+DeleteRequest+DeletionTypeEnum
Whether the subscription is to be fully cancelled or downgraded

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Reseller API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Remove-GResellerSubscription)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

