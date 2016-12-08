# Update-GDriveFile
## SYNOPSIS
Updates a file's metadata and/or content with patch semantics.

## SYNTAX

```
Update-GDriveFile [-FileId] <String> [[-FileBody] <File>] [[-AddParents] <String>]
 [[-KeepRevisionForever] <Boolean>] [[-OcrLanguage] <String>] [[-RemoveParents] <String>]
 [[-UseContentAsIndexableText] <Boolean>] [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Updates a file's metadata and/or content with patch semantics.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Update-GDriveFile -FileId $SomeFileIdString -FileBody $SomeFileObj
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

### -FileBody
The metadata for a file.

```yaml
Type: File
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -AddParents
A comma-separated list of parent IDs to add.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -KeepRevisionForever
Whether to set the 'keepForever' field in the new head revision.
This is only applicable to files with binary content in Drive.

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

### -OcrLanguage
A language hint for OCR processing during image import (ISO 639-1 code).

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

### -RemoveParents
A comma-separated list of parent IDs to remove.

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

### -UseContentAsIndexableText
Whether to use the uploaded content as indexable text.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 6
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

### Google.Apis.Drive.v3.Data.File
The metadata for a file.

### System.String
A comma-separated list of parent IDs to add.

### System.Boolean
Whether to set the 'keepForever' field in the new head revision.
This is only applicable to files with binary content in Drive.

### System.String
A language hint for OCR processing during image import (ISO 639-1 code).

### System.String
A comma-separated list of parent IDs to remove.

### System.Boolean
Whether to use the uploaded content as indexable text.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Update-GDriveFile)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

