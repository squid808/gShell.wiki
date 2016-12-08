# New-GResellerSeatsObj
## SYNOPSIS
Creates a new Reseller API Seats object.

## SYNTAX

```
New-GResellerSeatsObj [[-LicensedNumberOfSeats] <Int32>] [[-MaximumNumberOfSeats] <Int32>]
 [[-NumberOfSeats] <Int32>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Seats object which may be required as a parameter for some other Cmdlets in the Reseller API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Reseller.v1.Data.Seats

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GResellerSeatsObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -LicensedNumberOfSeats
Read-only field containing the current number of licensed seats for FLEXIBLE Google-Apps subscriptions and secondary subscriptions such as Google-Vault and Drive-storage.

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

### -MaximumNumberOfSeats
Maximum number of seats that can be purchased.
This needs to be provided only for a non-commitment plan.
For a commitment plan it is decided by the contract.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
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

### System.Int32
Read-only field containing the current number of licensed seats for FLEXIBLE Google-Apps subscriptions and secondary subscriptions such as Google-Vault and Drive-storage.

### System.Int32
Maximum number of seats that can be purchased.
This needs to be provided only for a non-commitment plan.
For a commitment plan it is decided by the contract.

### System.Int32
Number of seats to purchase.
This is applicable only for a commitment plan.

## OUTPUTS

### Google.Apis.Reseller.v1.Data.Seats

## NOTES
Part of the gShell Project, relating to the Google Reseller API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GResellerSeatsObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

