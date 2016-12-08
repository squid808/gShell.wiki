# Get-GDriveRevision
## SYNOPSIS
Gets a revision's metadata or content by ID.

## SYNTAX

### one (Default)
```
Get-GDriveRevision [-FileId] <String> [-RevisionId] <String> [[-AcknowledgeAbuse] <Boolean>]
 [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

### list
```
Get-GDriveRevision [-FileId] <String> [-All] [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf]
 [-Confirm]
```

## DESCRIPTION
Gets a revision's metadata or content by ID.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GDriveRevision -FileId $SomeFileIdString -RevisionId $SomeRevisionIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GDriveRevision -FileId $SomeFileIdString -All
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

### -RevisionId
The ID of the revision.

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

### -AcknowledgeAbuse
Whether the user is acknowledging the risk of downloading known malware or other abusive files.
This is only applicable when alt=media.

```yaml
Type: Boolean
Parameter Sets: one
Aliases: 

Required: False
Position: 2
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
The ID of the revision.

### System.Boolean
Whether the user is acknowledging the risk of downloading known malware or other abusive files.
This is only applicable when alt=media.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GDriveRevision)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

