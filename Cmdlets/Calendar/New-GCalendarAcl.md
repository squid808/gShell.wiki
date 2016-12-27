# New-GCalendarAcl
## SYNOPSIS
Creates an access control rule.

## SYNTAX

```
New-GCalendarAcl [-CalendarId] <String> [[-AclRuleBody] <AclRule>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Creates an access control rule.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GCalendarAcl -CalendarId $SomeCalendarIdString -AclRuleBody $SomeAclRuleObj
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

### -AclRuleBody
An AclRuleBody object

```yaml
Type: AclRule
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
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
Calendar identifier.
To retrieve calendar IDs call the calendarList.list method.
If you want to access the primary calendar of the currently logged in user, use the "primary" keyword.

### Google.Apis.Calendar.v3.Data.AclRule
An AclRuleBody object

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GCalendarAcl)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


