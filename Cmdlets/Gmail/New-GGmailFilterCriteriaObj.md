# New-GGmailFilterCriteriaObj
## SYNOPSIS
Creates a new Gmail API FilterCriteria object.

## SYNTAX

```
New-GGmailFilterCriteriaObj [[-ExcludeChats] <Boolean>] [[-From] <String>] [[-HasAttachment] <Boolean>]
 [[-NegatedQuery] <String>] [[-Query] <String>] [[-Size] <Int32>] [[-SizeComparison] <String>]
 [[-Subject] <String>] [[-To] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a FilterCriteria object which may be required as a parameter for some other Cmdlets in the Gmail API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Gmail.v1.Data.FilterCriteria

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>New-GGmailFilterCriteriaObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -ExcludeChats
Whether the response should exclude chats.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -From
The sender's display name or email address.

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

### -HasAttachment
Whether the message has any attachment.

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

### -NegatedQuery
Only return messages not matching the specified query.
Supports the same query format as the Gmail search box.
For example, "from:someuser@example.com rfc822msgid: is:unread".

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Query
Only return messages matching the specified query.
Supports the same query format as the Gmail search box.
For example, "from:someuser@example.com rfc822msgid: is:unread".

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Size
The size of the entire RFC822 message in bytes, including all headers and attachments.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 5
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SizeComparison
How the message size in bytes should be in relation to the size field.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 6
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Subject
Case-insensitive phrase found in the message's subject.
Trailing and leading whitespace are be trimmed and adjacent spaces are collapsed.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 7
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -To
The recipient's display name or email address.
Includes recipients in the "to", "cc", and "bcc" header fields.
You can use simply the local part of the email address.
For example, "example" and "example@" both match "example@gmail.com".
This field is case-insensitive.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 8
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

## INPUTS

### System.Boolean
Whether the response should exclude chats.

### System.String
The sender's display name or email address.

### System.Boolean
Whether the message has any attachment.

### System.String
Only return messages not matching the specified query.
Supports the same query format as the Gmail search box.
For example, "from:someuser@example.com rfc822msgid: is:unread".

### System.String
Only return messages matching the specified query.
Supports the same query format as the Gmail search box.
For example, "from:someuser@example.com rfc822msgid: is:unread".

### System.Int32
The size of the entire RFC822 message in bytes, including all headers and attachments.

### System.String
How the message size in bytes should be in relation to the size field.

### System.String
Case-insensitive phrase found in the message's subject.
Trailing and leading whitespace are be trimmed and adjacent spaces are collapsed.

### System.String
The recipient's display name or email address.
Includes recipients in the "to", "cc", and "bcc" header fields.
You can use simply the local part of the email address.
For example, "example" and "example@" both match "example@gmail.com".
This field is case-insensitive.

## OUTPUTS

### Google.Apis.Gmail.v1.Data.FilterCriteria

## NOTES
Part of the gShell Project, relating to the Google Gmail API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GGmailFilterCriteriaObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


