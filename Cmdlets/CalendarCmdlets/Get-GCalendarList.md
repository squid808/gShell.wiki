# Get-GCalendarList
## SYNOPSIS
Returns an entry on the user's calendar list.

## SYNTAX

### one (Default)
```
Get-GCalendarList [-CalendarId] <String> [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

### list
```
Get-GCalendarList [-All] [[-MaxResults] <Int32>] [[-MinAccessRole] <MinAccessRoleEnum>]
 [[-ShowDeleted] <Boolean>] [[-ShowHidden] <Boolean>] [[-SyncToken] <String>] [-TargetUserEmail <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Returns an entry on the user's calendar list.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GCalendarList -CalendarId $SomeCalendarIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GCalendarList -All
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
Parameter Sets: one
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -All
A switch to list all results

```yaml
Type: SwitchParameter
Parameter Sets: list
Aliases: 

Required: True
Position: 0
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -MaxResults
Maximum number of entries returned on one result page.
By default the value is 100 entries.
The page size can never be larger than 250 entries.
Optional.

```yaml
Type: Int32
Parameter Sets: list
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MinAccessRole
The minimum access role for the user in the returned entries.
Optional.
The default is no restriction.

Possible values: FreeBusyReader, Owner, Reader, Writer

```yaml
Type: MinAccessRoleEnum
Parameter Sets: list
Aliases: 
Accepted values: FreeBusyReader, Owner, Reader, Writer

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ShowDeleted
Whether to include deleted calendar list entries in the result.
Optional.
The default is False.

```yaml
Type: Boolean
Parameter Sets: list
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ShowHidden
Whether to show hidden entries.
Optional.
The default is False.

```yaml
Type: Boolean
Parameter Sets: list
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SyncToken
Token obtained from the nextSyncToken field returned on the last page of results from the previous list request.
It makes the result of this list request contain only entries that have changed since then.
If only read-only fields such as calendar properties or ACLs have changed, the entry won't be returned.
All entries deleted and hidden since the previous list request will always be in the result set and it is not allowed to set showDeleted neither showHidden to False.To ensure client state consistency minAccessRole query parameter cannot be specified together with nextSyncToken.If the syncToken expires, the server will respond with a 410 GONE response code and the client should clear its storage and perform a full synchronization without any syncToken.Learn more about incremental synchronization.Optional.
The default is to return all entries.

```yaml
Type: String
Parameter Sets: list
Aliases: 

Required: False
Position: 5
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

### System.Int32
Maximum number of entries returned on one result page.
By default the value is 100 entries.
The page size can never be larger than 250 entries.
Optional.

### Google.Apis.Calendar.v3.CalendarListResource+ListRequest+MinAccessRoleEnum
The minimum access role for the user in the returned entries.
Optional.
The default is no restriction.

### System.Boolean
Whether to include deleted calendar list entries in the result.
Optional.
The default is False.

### System.Boolean
Whether to show hidden entries.
Optional.
The default is False.

### System.String
Token obtained from the nextSyncToken field returned on the last page of results from the previous list request.
It makes the result of this list request contain only entries that have changed since then.
If only read-only fields such as calendar properties or ACLs have changed, the entry won't be returned.
All entries deleted and hidden since the previous list request will always be in the result set and it is not allowed to set showDeleted neither showHidden to False.To ensure client state consistency minAccessRole query parameter cannot be specified together with nextSyncToken.If the syncToken expires, the server will respond with a 410 GONE response code and the client should clear its storage and perform a full synchronization without any syncToken.Learn more about incremental synchronization.Optional.
The default is to return all entries.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GCalendarList)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

