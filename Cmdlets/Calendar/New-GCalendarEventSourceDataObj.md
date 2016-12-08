# New-GCalendarEventSourceDataObj
## SYNOPSIS
Creates a new Calendar API Event.SourceData object.

## SYNTAX

```
New-GCalendarEventSourceDataObj [[-Title] <String>] [[-Url] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Event.SourceData object which may be required as a parameter for some other Cmdlets in the Calendar API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Calendar.v3.Data.Event.SourceData

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GCalendarEventSourceDataObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Title
Title of the source; for example a title of a web page or an email subject.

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

### -Url
URL of the source pointing to a resource.
The URL scheme must be HTTP or HTTPS.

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
Title of the source; for example a title of a web page or an email subject.

### System.String
URL of the source pointing to a resource.
The URL scheme must be HTTP or HTTPS.

## OUTPUTS

### Google.Apis.Calendar.v3.Data.Event+SourceData

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GCalendarEvent.SourceDataObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

