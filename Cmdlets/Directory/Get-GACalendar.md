# Get-GACalendar
## SYNOPSIS
Retrieves a calendar resource.

## SYNTAX

### One (Default)
```
Get-GACalendar [-CalendarResourceId] <String> [[-Customer] <String>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### List
```
Get-GACalendar [-All] [[-MaxResults] <Int32>] [[-Customer] <String>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Retrieves a calendar resource.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GACalendar -CalendarResourceId $SomeCalendarResourceIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GACalendar -All
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CalendarResourceId
The unique ID of the calendar resource to retrieve.

```yaml
Type: String
Parameter Sets: One
Aliases: 

Required: True
Position: 0
Default value: 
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

### -MaxResults
Maximum number of results to return.

```yaml
Type: Int32
Parameter Sets: List
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Customer
The unique ID for the customer's Google account.
As an account administrator, you can also use the my_customer alias to represent your account's customer ID.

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

### -StandardQueryParams
A Standard Query Parameters Object.

```yaml
Type: StandardQueryParameters
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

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

## INPUTS

### System.String
The unique ID of the calendar resource to retrieve.

### System.Int32
Maximum number of results to return.

### System.String
The unique ID for the customer's Google account.
As an account administrator, you can also use the my_customer alias to represent your account's customer ID.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GACalendar)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


