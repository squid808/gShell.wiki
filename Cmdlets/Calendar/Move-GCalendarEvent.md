# Move-GCalendarEvent
## SYNOPSIS
Moves an event to another calendar, i.e.
changes an event's organizer.

## SYNTAX

```
Move-GCalendarEvent [-CalendarId] <String> [-EventId] <String> [-Destination] <String>
 [[-SendNotifications] <Boolean>] [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Moves an event to another calendar, i.e.
changes an event's organizer.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Move-GCalendarEvent -CalendarId $SomeCalendarIdString -EventId $SomeEventIdString -Destination $SomeDestinationString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CalendarId
Calendar identifier of the source calendar where the event currently is on.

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

### -EventId
Event identifier.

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

### -Destination
Calendar identifier of the target calendar where the event is to be moved to.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SendNotifications
Whether to send notifications about the change of the event's organizer.
Optional.
The default is False.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TargetUserEmail
The email account to be targeted by the service account.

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
Calendar identifier of the source calendar where the event currently is on.

### System.String
Event identifier.

### System.String
Calendar identifier of the target calendar where the event is to be moved to.

### System.Boolean
Whether to send notifications about the change of the event's organizer.
Optional.
The default is False.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Move-GCalendarEvent)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

