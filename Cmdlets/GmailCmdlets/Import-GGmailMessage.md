# Import-GGmailMessage
## SYNOPSIS
Imports a message into only this user's mailbox, with standard email delivery scanning and classification similar to receiving via SMTP.
Does not send a message.

## SYNTAX

```
Import-GGmailMessage [-UserId] <String> [[-MessageBody] <Message>] [[-Deleted] <Boolean>]
 [[-InternalDateSource] <InternalDateSourceEnum>] [[-NeverMarkSpam] <Boolean>]
 [[-ProcessForCalendar] <Boolean>] [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Imports a message into only this user's mailbox, with standard email delivery scanning and classification similar to receiving via SMTP.
Does not send a message.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Import-GGmailMessage -UserId $SomeUserIdString -MessageBody $SomeMessageObj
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

### -MessageBody
An email message.

```yaml
Type: Message
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -Deleted
Mark the email as permanently deleted (not TRASH) and only visible in Google Apps Vault to a Vault administrator.
Only used for Google Apps for Work accounts.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -InternalDateSource
Source for Gmail's internal date of the message.

Possible values: DateHeader, ReceivedTime

```yaml
Type: InternalDateSourceEnum
Parameter Sets: (All)
Aliases: 
Accepted values: DateHeader, ReceivedTime

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -NeverMarkSpam
Ignore the Gmail spam classifier decision and never mark this email as SPAM in the mailbox.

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

### -ProcessForCalendar
Process calendar invites in the email and add any extracted meetings to the Google Calendar for this user.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 5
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

### Google.Apis.Gmail.v1.Data.Message
An email message.

### System.Boolean
Mark the email as permanently deleted (not TRASH) and only visible in Google Apps Vault to a Vault administrator.
Only used for Google Apps for Work accounts.

### Google.Apis.Gmail.v1.UsersResource+MessagesResource+ImportRequest+InternalDateSourceEnum
Source for Gmail's internal date of the message.

### System.Boolean
Ignore the Gmail spam classifier decision and never mark this email as SPAM in the mailbox.

### System.Boolean
Process calendar invites in the email and add any extracted meetings to the Google Calendar for this user.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Gmail API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Import-GGmailMessage)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

