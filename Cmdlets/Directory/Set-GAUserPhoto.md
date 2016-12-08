# Set-GAUserPhoto
## SYNOPSIS
Add a photo for the user.
This method supports patch semantics.

## SYNTAX

```
Set-GAUserPhoto [-UserKey] <String> [-Path] <String> [[-Height] <Int32>] [[-MimeType] <MimeTypeEnum>]
 [[-Width] <Int32>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Add a photo for the user.
This method supports patch semantics.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GAUserPhoto -UserKey $SomeUserKeyString -UserPhotoBody $SomeUserPhotoObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserKey
Email or immutable Id of the user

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

### -Path
Path to the source file

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Height
Height in pixels of the photo

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MimeType
Mime Type of the photo

Possible values: JPEG, PNG, GIF, BMP, TIFF

```yaml
Type: MimeTypeEnum
Parameter Sets: (All)
Aliases: 
Accepted values: JPEG, PNG, GIF, BMP, TIFF

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Width
Width in pixels of the photo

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
Email or immutable Id of the user

### System.String
Path to the source file

### System.Int32
Height in pixels of the photo

### gShell.Cmdlets.Directory.GAUserPhoto.MimeTypeEnum
Mime Type of the photo

### System.Int32
Width in pixels of the photo

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GAUserPhoto)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

