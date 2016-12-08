# New-GDriveReply
## SYNOPSIS
Creates a new reply to a comment.

## SYNTAX

```
New-GDriveReply [-FileId] <String> [-CommentId] <String> [[-ReplyBody] <Reply>] [-TargetUserEmail <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Creates a new reply to a comment.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDriveReply -FileId $SomeFileIdString -CommentId $SomeCommentIdString -ReplyBody $SomeReplyObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -FileId
The ID of the file.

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

### -CommentId
The ID of the comment.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ReplyBody
A reply to a comment on a file.

```yaml
Type: Reply
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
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

### System.String
The ID of the file.

### System.String
The ID of the comment.

### Google.Apis.Drive.v3.Data.Reply
A reply to a comment on a file.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDriveReply)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

