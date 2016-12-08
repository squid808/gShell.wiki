# Get-GRepUserUsageReport
## SYNOPSIS
Retrieves a report which is a collection of properties / statistics for a set of users.

## SYNTAX

### datetime (Default)
```
Get-GRepUserUsageReport [-Date] <DateTime> [-UserKey] <String> [[-CustomerId] <String>] [[-Filters] <String>]
 [[-Parameters] <String>] [[-MaxResults] <Int32>] [-Domain <String>] [-WhatIf] [-Confirm]
```

### datestring
```
Get-GRepUserUsageReport [-DateString] <String> [-UserKey] <String> [[-CustomerId] <String>]
 [[-Filters] <String>] [[-Parameters] <String>] [[-MaxResults] <Int32>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Retrieves a report which is a collection of properties / statistics for a set of users.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GRepUserUsageReport -UserKey $SomeUserKeyString -Date $SomeDateString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -DateString
Represents the date in yyyy-mm-dd format for which the data is to be fetched.

```yaml
Type: String
Parameter Sets: datestring
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Date
A DateTime object for which the data is to be fetched.

```yaml
Type: DateTime
Parameter Sets: datetime
Aliases: 

Required: True
Position: 0
Default value: 1/1/0001 12:00:00 AM
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserKey
Represents the profile id or the user email for which the data should be filtered.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -CustomerId
Represents the customer for which the data is to be fetched.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Filters
Represents the set of filters including parameter operator value.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Parameters
Represents the application name, parameter name pairs to fetch in csv as app_name1:param_name1, app_name2:param_name2.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -MaxResults
Maximum number of results to return.
Maximum allowed is 1000

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 5
Default value: 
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

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Reports API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GRepUserUsageReport)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

