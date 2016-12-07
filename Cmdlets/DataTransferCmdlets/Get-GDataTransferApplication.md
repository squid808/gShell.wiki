# Get-GDataTransferApplication
## SYNOPSIS
Retrieves information about an application for the given application ID.

## SYNTAX

### One
```
Get-GDataTransferApplication [-ApplicationId] <Int64> [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### List
```
Get-GDataTransferApplication [-All] [[-CustomerId] <String>] [[-MaxResults] <Int32>] [-GAuthId <String>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
Retrieves information about an application for the given application ID.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>Get-GDataTransferApplication -ApplicationId $SomeApplicationId
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\>Get-GDataTransferApplication -All
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -ApplicationId
ID of the application resource to be retrieved.

```yaml
Type: Int64
Parameter Sets: One
Aliases: 

Required: True
Position: 0
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -All
A switch to list all results

```yaml
Type: SwitchParameter
Parameter Sets: List
Aliases: 

Required: True
Position: 0
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -CustomerId
Immutable ID of the Google Apps account.

```yaml
Type: String
Parameter Sets: List
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaxResults
Maximum number of results to return.
Default is 100.

```yaml
Type: Int32
Parameter Sets: List
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -GAuthId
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

### System.Int64
ID of the application resource to be retrieved.

### System.String
Immutable ID of the Google Apps account.

### System.Int32
Maximum number of results to return.
Default is 100.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google DataTransfer API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GDataTransferApplication)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

