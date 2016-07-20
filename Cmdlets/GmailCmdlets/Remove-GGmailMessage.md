# Remove-GGmailMessage
## SYNOPSIS
Immediately and permanently deletes the specified message.
This operation cannot be undone.
Prefer messages.trash instead.

## SYNTAX

### one (Default)
```
Remove-GGmailMessage [-UserId] <String> [-Id] <String> [-Force] [-TargetUserEmail <String>] [-Domain <String>]
 [-WhatIf] [-Confirm]
```

### batch
```
Remove-GGmailMessage [-UserId] <String> [[-BatchDeleteIds] <String[]>] [-Force] [-TargetUserEmail <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Immediately and permanently deletes the specified message.
This operation cannot be undone.
Prefer messages.trash instead.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Remove-GGmailMessage -UserId $SomeUserIdString -Id $SomeIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Remove-GGmailMessage -UserId $SomeUserIdString -BatchDeleteMessagesRequestBody $SomeBatchDeleteMessagesRequestObj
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

### -Id
The ID of the message to delete.

```yaml
Type: String
Parameter Sets: one
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -BatchDeleteIds
The IDs of the messages to delete.

```yaml
Type: String[]
Parameter Sets: batch
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Force
A switch to run the cmdlet without prompting

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: False
Accept pipeline input: False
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
The ID of the message to delete.

### System.String[]
The IDs of the messages to delete.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Gmail API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Remove-GGmailMessage)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

