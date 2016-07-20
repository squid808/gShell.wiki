# Watch-GDriveFile
## SYNOPSIS
Subscribes to changes to a file

## SYNTAX

```
Watch-GDriveFile [-FileId] <String> [[-ChannelBody] <Channel>] [[-AcknowledgeAbuse] <Boolean>]
 [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Subscribes to changes to a file

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Watch-GDriveFile -FileId $SomeFileIdString -ChannelBody $SomeChannelObj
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

### -ChannelBody
An notification channel used to watch for resource changes.

```yaml
Type: Channel
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -AcknowledgeAbuse
Whether the user is acknowledging the risk of downloading known malware or other abusive files.
This is only applicable when alt=media.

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

### Google.Apis.Drive.v3.Data.Channel
An notification channel used to watch for resource changes.

### System.Boolean
Whether the user is acknowledging the risk of downloading known malware or other abusive files.
This is only applicable when alt=media.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Watch-GDriveFile)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

