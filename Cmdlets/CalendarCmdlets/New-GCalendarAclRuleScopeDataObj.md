# New-GCalendarAclRuleScopeDataObj
## SYNOPSIS
Creates a new Calendar API AclRule.ScopeData object.

## SYNTAX

```
New-GCalendarAclRuleScopeDataObj [[-Type] <String>] [[-Value] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a AclRule.ScopeData object which may be required as a parameter for some other Cmdlets in the Calendar API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Calendar.v3.Data.AclRule.ScopeData

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GCalendarAclRuleScopeDataObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Type
The type of the scope.
Possible values are:- "default" - The public scope.
This is the default value.- "user" - Limits the scope to a single user.- "group" - Limits the scope to a group.- "domain" - Limits the scope to a domain.
Note: The permissions granted to the "default", or public, scope apply to any user, authenticated or not.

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

### -Value
The email address of a user or group, or the name of a domain, depending on the scope type.
Omitted for type "default".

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
The type of the scope.
Possible values are:- "default" - The public scope.
This is the default value.- "user" - Limits the scope to a single user.- "group" - Limits the scope to a group.- "domain" - Limits the scope to a domain.
Note: The permissions granted to the "default", or public, scope apply to any user, authenticated or not.

### System.String
The email address of a user or group, or the name of a domain, depending on the scope type.
Omitted for type "default".

## OUTPUTS

### Google.Apis.Calendar.v3.Data.AclRule+ScopeData

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GCalendarAclRule.ScopeDataObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

