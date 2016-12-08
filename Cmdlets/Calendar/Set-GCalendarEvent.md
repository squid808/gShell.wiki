# Set-GCalendarEvent
## SYNOPSIS
Updates an event.
This method supports patch semantics.

## SYNTAX

```
Set-GCalendarEvent [-CalendarId] <String> [-EventId] <String> [[-EventBody] <Event>]
 [[-AlwaysIncludeEmail] <Boolean>] [[-MaxAttendees] <Int32>] [[-SendNotifications] <Boolean>]
 [[-SupportsAttachments] <Boolean>] [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Updates an event.
This method supports patch semantics.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GCalendarEvent -CalendarId $SomeCalendarIdString -EventId $SomeEventIdString -EventBody $SomeEventObj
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

### -EventBody
{{Fill EventBody Description}}

```yaml
Type: Event
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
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
Position: 3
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
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SendNotifications
Whether to send notifications about the event update (e.g.
attendee's responses, title changes, etc.).
Optional.
The default is False.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 5
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SupportsAttachments
Whether API client performing operation supports event attachments.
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
Event identifier.

### Google.Apis.Calendar.v3.Data.Event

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

### System.Boolean
Whether to send notifications about the event update (e.g.
attendee's responses, title changes, etc.).
Optional.
The default is False.

### System.Boolean
Whether API client performing operation supports event attachments.
Optional.
The default is False.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GCalendarEvent)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

