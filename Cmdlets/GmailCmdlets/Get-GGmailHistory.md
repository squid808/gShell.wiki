# Get-GGmailHistory
## SYNOPSIS
Lists the history of all changes to the given mailbox.
History results are returned in chronological order (increasing historyId).

## SYNTAX

```
Get-GGmailHistory [-UserId] <String> [[-LabelId] <String>] [[-MaxResults] <Int32>] [[-StartHistoryId] <UInt64>]
 [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Lists the history of all changes to the given mailbox.
History results are returned in chronological order (increasing historyId).

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GGmailHistory -UserId $SomeUserIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserId
The user's email address.
The special value me can be used to indicate the authenticated user.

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

### -LabelId
Only return messages with a label matching the ID.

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

### -MaxResults
The maximum number of history records to return.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StartHistoryId
Required.
Returns history records after the specified startHistoryId.
The supplied startHistoryId should be obtained from the historyId of a message, thread, or previous list response.
History IDs increase chronologically but are not contiguous with random gaps in between valid IDs.
Supplying an invalid or out of date startHistoryId typically returns an HTTP 404 error code.
A historyId is typically valid for at least a week, but in some rare circumstances may be valid for only a few hours.
If you receive an HTTP 404 error response, your application should perform a full sync.
If you receive no nextPageToken in the response, there are no updates to retrieve and you can store the returned historyId for a future request.

```yaml
Type: UInt64
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TargetUserEmail
{{Fill TargetUserEmail Description}}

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
The user's email address.
The special value me can be used to indicate the authenticated user.

### System.String
Only return messages with a label matching the ID.

### System.Int32
The maximum number of history records to return.

### System.UInt64
Required.
Returns history records after the specified startHistoryId.
The supplied startHistoryId should be obtained from the historyId of a message, thread, or previous list response.
History IDs increase chronologically but are not contiguous with random gaps in between valid IDs.
Supplying an invalid or out of date startHistoryId typically returns an HTTP 404 error code.
A historyId is typically valid for at least a week, but in some rare circumstances may be valid for only a few hours.
If you receive an HTTP 404 error response, your application should perform a full sync.
If you receive no nextPageToken in the response, there are no updates to retrieve and you can store the returned historyId for a future request.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Gmail API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GGmailHistory)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

