# Watch-GCalendarList
## SYNOPSIS
Watch for changes to CalendarList resources.

## SYNTAX

```
Watch-GCalendarList [[-ChannelBody] <Channel>] [[-MaxResults] <Int32>] [[-MinAccessRole] <MinAccessRoleEnum>]
 [[-ShowDeleted] <Boolean>] [[-ShowHidden] <Boolean>] [[-SyncToken] <String>] [-TargetUserEmail <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Watch for changes to CalendarList resources.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Watch-GCalendarList -ChannelBody $SomeChannelObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -ChannelBody
{{Fill ChannelBody Description}}

```yaml
Type: Channel
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -MaxResults
Maximum number of entries returned on one result page.
By default the value is 100 entries.
The page size can never be larger than 250 entries.
Optional.

```yaml
Type: Int32
Parameter Sets: (All)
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
Parameter Sets: (All)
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
Parameter Sets: (All)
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
Parameter Sets: (All)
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
Parameter Sets: (All)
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

### Google.Apis.Calendar.v3.Data.Channel

### System.Int32
Maximum number of entries returned on one result page.
By default the value is 100 entries.
The page size can never be larger than 250 entries.
Optional.

### Google.Apis.Calendar.v3.CalendarListResource+WatchRequest+MinAccessRoleEnum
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

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Watch-GCalendarList)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

