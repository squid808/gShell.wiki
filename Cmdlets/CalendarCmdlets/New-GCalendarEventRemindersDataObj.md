# New-GCalendarEventRemindersDataObj
## SYNOPSIS
Creates a new Calendar API Event.RemindersData object.

## SYNTAX

```
New-GCalendarEventRemindersDataObj
 [[-Overrides] <System.Collections.Generic.IList`1[Google.Apis.Calendar.v3.Data.EventReminder]>]
 [[-UseDefault] <Boolean>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Event.RemindersData object which may be required as a parameter for some other Cmdlets in the Calendar API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Calendar.v3.Data.Event.RemindersData

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GCalendarEventRemindersDataObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Overrides
If the event doesn't use the default reminders, this lists the reminders specific to the event, or, if not set, indicates that no reminders are set for this event.
The maximum number of override reminders is 5.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Calendar.v3.Data.EventReminder]
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -UseDefault
Whether the default reminders of the calendar apply to the event.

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

### System.Collections.Generic.IList`1[[Google.Apis.Calendar.v3.Data.EventReminder, gShell, Version=0.0.9.0, Culture=neutral, PublicKeyToken=null]]
If the event doesn't use the default reminders, this lists the reminders specific to the event, or, if not set, indicates that no reminders are set for this event.
The maximum number of override reminders is 5.

### System.Boolean
Whether the default reminders of the calendar apply to the event.

## OUTPUTS

### Google.Apis.Calendar.v3.Data.Event+RemindersData

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GCalendarEvent.RemindersDataObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

