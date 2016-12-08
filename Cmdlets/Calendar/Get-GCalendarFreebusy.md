# Get-GCalendarFreebusy
## SYNOPSIS
Returns free/busy information for a set of calendars.

## SYNTAX

```
Get-GCalendarFreebusy [[-FreeBusyRequestBody] <FreeBusyRequest>] [-TargetUserEmail <String>] [-Domain <String>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
Returns free/busy information for a set of calendars.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GCalendarFreebusy -FreeBusyRequestBody $SomeFreeBusyRequestObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -FreeBusyRequestBody
{{Fill FreeBusyRequestBody Description}}

```yaml
Type: FreeBusyRequest
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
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

### Google.Apis.Calendar.v3.Data.FreeBusyRequest

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GCalendarFreebusy)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

