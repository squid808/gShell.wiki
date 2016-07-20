# Remove-GACalendar
## SYNOPSIS
Deletes a calendar resource.

## SYNTAX

```
Remove-GACalendar [-Customer] <String> [-CalendarResourceId] <String> [-Force] [-Domain <String>] [-WhatIf]
 [-Confirm]
```

## DESCRIPTION
Deletes a calendar resource.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Remove-GACalendar -Customer $SomeCustomerString -CalendarResourceId $SomeCalendarResourceIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Customer
The unique ID for the customer's Google account.
As an account administrator, you can also use the my_customer alias to represent your account's customer ID.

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

### -CalendarResourceId
The unique ID of the calendar resource to delete.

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
The unique ID for the customer's Google account.
As an account administrator, you can also use the my_customer alias to represent your account's customer ID.

### System.String
The unique ID of the calendar resource to delete.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Remove-GACalendar)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

