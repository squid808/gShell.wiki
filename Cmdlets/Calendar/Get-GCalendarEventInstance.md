# Get-GCalendarEventInstance
## SYNOPSIS
Returns instances of the specified recurring event.

## SYNTAX

```
Get-GCalendarEventInstance [-CalendarId] <String> [-EventId] <String> [[-AlwaysIncludeEmail] <Boolean>]
 [[-MaxAttendees] <Int32>] [[-MaxResults] <Int32>] [[-OriginalStart] <String>] [[-ShowDeleted] <Boolean>]
 [[-TimeMax] <DateTime>] [[-TimeMin] <DateTime>] [[-TimeZone] <String>] [-TargetUserEmail <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Returns instances of the specified recurring event.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GCalendarEventInstance -CalendarId $SomeCalendarIdString -EventId $SomeEventIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CalendarId
Calendar identifier.
To retrieve calendar IDs call the calendarList.list method.
If you want to access the primary calendar of the currently logged in user, use the "primary" keyword.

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
Recurring event identifier.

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

### -AlwaysIncludeEmail
Whether to always include a value in the email field for the organizer, creator and attendees, even if no real email is available (i.e.
a generated, non-working value will be provided).
The use of this option is discouraged and should only be used by clients which cannot handle the absence of an email address value in the mentioned places.
Optional.
The default is False.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaxAttendees
The maximum number of attendees to include in the response.
If there are more than the specified number of attendees, only the participant is returned.
Optional.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaxResults
Maximum number of events returned on one result page.
By default the value is 250 events.
The page size can never be larger than 2500 events.
Optional.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -OriginalStart
The original start time of the instance in the result.
Optional.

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

### -ShowDeleted
Whether to include deleted events (with status equals "cancelled") in the result.
Cancelled instances of recurring events will still be included if singleEvents is False.
Optional.
The default is False.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 6
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TimeMax
Upper bound (exclusive) for an event's start time to filter by.
Optional.
The default is not to filter by start time.
Must be an RFC3339 timestamp with mandatory time zone offset.

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases: 

Required: False
Position: 7
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TimeMin
Lower bound (inclusive) for an event's end time to filter by.
Optional.
The default is not to filter by end time.
Must be an RFC3339 timestamp with mandatory time zone offset.

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases: 

Required: False
Position: 8
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TimeZone
Time zone used in the response.
Optional.
The default is the time zone of the calendar.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 9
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
Calendar identifier.
To retrieve calendar IDs call the calendarList.list method.
If you want to access the primary calendar of the currently logged in user, use the "primary" keyword.

### System.String
Recurring event identifier.

### System.Boolean
Whether to always include a value in the email field for the organizer, creator and attendees, even if no real email is available (i.e.
a generated, non-working value will be provided).
The use of this option is discouraged and should only be used by clients which cannot handle the absence of an email address value in the mentioned places.
Optional.
The default is False.

### System.Int32
The maximum number of attendees to include in the response.
If there are more than the specified number of attendees, only the participant is returned.
Optional.

### System.Int32
Maximum number of events returned on one result page.
By default the value is 250 events.
The page size can never be larger than 2500 events.
Optional.

### System.String
The original start time of the instance in the result.
Optional.

### System.Boolean
Whether to include deleted events (with status equals "cancelled") in the result.
Cancelled instances of recurring events will still be included if singleEvents is False.
Optional.
The default is False.

### System.DateTime
Upper bound (exclusive) for an event's start time to filter by.
Optional.
The default is not to filter by start time.
Must be an RFC3339 timestamp with mandatory time zone offset.

### System.DateTime
Lower bound (inclusive) for an event's end time to filter by.
Optional.
The default is not to filter by end time.
Must be an RFC3339 timestamp with mandatory time zone offset.

### System.String
Time zone used in the response.
Optional.
The default is the time zone of the calendar.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GCalendarEventInstance)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

