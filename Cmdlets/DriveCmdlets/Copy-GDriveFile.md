# Copy-GDriveFile
## SYNOPSIS
Creates a copy of a file and applies any requested updates with patch semantics.

## SYNTAX

```
Copy-GDriveFile [-FileId] <String> [[-FileBody] <File>] [[-IgnoreDefaultVisibility] <Boolean>]
 [[-KeepRevisionForever] <Boolean>] [[-OcrLanguage] <String>] [-TargetUserEmail <String>] [-Domain <String>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
Creates a copy of a file and applies any requested updates with patch semantics.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Copy-GDriveFile -FileId $SomeFileIdString -FileBody $SomeFileObj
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

### -IgnoreDefaultVisibility
Whether to ignore the domain's default visibility settings for the created file.
Domain administrators can choose to make all uploaded files visible to the domain by default; this parameter bypasses that behavior for the request.
Permissions are still inherited from parent folders.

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

### System.Boolean
Whether to ignore the domain's default visibility settings for the created file.
Domain administrators can choose to make all uploaded files visible to the domain by default; this parameter bypasses that behavior for the request.
Permissions are still inherited from parent folders.

### System.Boolean
Whether to set the 'keepForever' field in the new head revision.
This is only applicable to files with binary content in Drive.

### System.String
A language hint for OCR processing during image import (ISO 639-1 code).

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Copy-GDriveFile)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

