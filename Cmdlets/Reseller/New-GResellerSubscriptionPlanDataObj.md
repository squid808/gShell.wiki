# New-GResellerSubscriptionPlanDataObj
## SYNOPSIS
Creates a new Reseller API Subscription.PlanData object.

## SYNTAX

```
New-GResellerSubscriptionPlanDataObj [[-CommitmentInterval] <CommitmentIntervalData>]
 [[-IsCommitmentPlan] <Boolean>] [[-PlanName] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Subscription.PlanData object which may be required as a parameter for some other Cmdlets in the Reseller API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Reseller.v1.Data.Subscription.PlanData

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GResellerSubscriptionPlanDataObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CommitmentInterval
Interval of the commitment if it is a commitment plan.

```yaml
Type: CommitmentIntervalData
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -IsCommitmentPlan
Whether the plan is a commitment plan or not.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -PlanName
The plan name of this subscription's plan.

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

### Google.Apis.Reseller.v1.Data.Subscription+PlanData+CommitmentIntervalData
Interval of the commitment if it is a commitment plan.

### System.Boolean
Whether the plan is a commitment plan or not.

### System.String
The plan name of this subscription's plan.

## OUTPUTS

### Google.Apis.Reseller.v1.Data.Subscription+PlanData

## NOTES
Part of the gShell Project, relating to the Google Reseller API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GResellerSubscription.PlanDataObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

