# New-GCalendarEventOrganizerDataObj
## SYNOPSIS
Creates a new Calendar API Event.OrganizerData object.

## SYNTAX

```
New-GCalendarEventOrganizerDataObj [[-DisplayName] <String>] [[-Email] <String>] [[-Id] <String>]
 [[-Self] <Boolean>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Event.OrganizerData object which may be required as a parameter for some other Cmdlets in the Calendar API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Calendar.v3.Data.Event.OrganizerData

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GCalendarEventOrganizerDataObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -DisplayName
The organizer's name, if available.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Email
The organizer's email address, if available.
It must be a valid email address as per RFC5322.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Id
The organizer's Profile ID, if available.
It corresponds to theid field in the People collection of the Google+ API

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

### -Self
Whether the organizer corresponds to the calendar on which this copy of the event appears.
Read-only.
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
The organizer's name, if available.

### System.String
The organizer's email address, if available.
It must be a valid email address as per RFC5322.

### System.String
The organizer's Profile ID, if available.
It corresponds to theid field in the People collection of the Google+ API

### System.Boolean
Whether the organizer corresponds to the calendar on which this copy of the event appears.
Read-only.
The default is False.

## OUTPUTS

### Google.Apis.Calendar.v3.Data.Event+OrganizerData

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GCalendarEvent.OrganizerDataObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

