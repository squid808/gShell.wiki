# Import-GCalendarEvent
## SYNOPSIS
Imports an event.
This operation is used to add a private copy of an existing event to a calendar.

## SYNTAX

```
Import-GCalendarEvent [-CalendarId] <String> [[-EventBody] <Event>] [[-SupportsAttachments] <Boolean>]
 [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Imports an event.
This operation is used to add a private copy of an existing event to a calendar.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Import-GCalendarEvent -CalendarId $SomeCalendarIdString -EventBody $SomeEventObj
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

### -SupportsAttachments
Whether API client performing operation supports event attachments.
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

### Google.Apis.Calendar.v3.Data.Event

### System.Boolean
Whether API client performing operation supports event attachments.
Optional.
The default is False.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Import-GCalendarEvent)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

