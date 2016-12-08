# Get-GDriveComment
## SYNOPSIS
Gets a comment by ID.

## SYNTAX

### one
```
Get-GDriveComment [-FileId] <String> [-CommentId] <String> [[-IncludeDeleted] <Boolean>]
 [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

### list
```
Get-GDriveComment [-FileId] <String> [-All] [[-IncludeDeleted] <Boolean>] [[-PageSize] <Int32>]
 [[-StartModifiedTime] <String>] [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Gets a comment by ID.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GDriveComment -FileId $SomeFileIdString -CommentId $SomeCommentIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GDriveComment -FileId $SomeFileIdString -All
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
Parameter Sets: one
Aliases: 

Required: True
Position: 1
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
Position: 1
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludeDeleted
Whether to return deleted comments.
Deleted comments will not include their original content.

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

### -PageSize
The maximum number of comments to return per page.

```yaml
Type: Int32
Parameter Sets: list
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StartModifiedTime
The minimum value of 'modifiedTime' for the result comments (RFC 3339 date-time).

```yaml
Type: String
Parameter Sets: list
Aliases: 

Required: False
Position: 4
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
The ID of the file.

### System.String
The ID of the comment.

### System.Boolean
Whether to return deleted comments.
Deleted comments will not include their original content.

### System.Int32
The maximum number of comments to return per page.

### System.String
The minimum value of 'modifiedTime' for the result comments (RFC 3339 date-time).

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GDriveComment)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

