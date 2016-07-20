# New-GDriveFileVideoMediaMetadataDataObj
## SYNOPSIS
Creates a new Drive API File.VideoMediaMetadataData object.

## SYNTAX

```
New-GDriveFileVideoMediaMetadataDataObj [[-DurationMillis] <Int64>] [[-Height] <Int32>] [[-Width] <Int32>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a File.VideoMediaMetadataData object which may be required as a parameter for some other Cmdlets in the Drive API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Drive.v3.Data.File.VideoMediaMetadataData

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDriveFileVideoMediaMetadataDataObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -DurationMillis
The duration of the video in milliseconds.

```yaml
Type: Int64
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Height
The height of the video in pixels.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Width
The width of the video in pixels.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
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

### System.Int64
The duration of the video in milliseconds.

### System.Int32
The height of the video in pixels.

### System.Int32
The width of the video in pixels.

## OUTPUTS

### Google.Apis.Drive.v3.Data.File+VideoMediaMetadataData

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDriveFile.VideoMediaMetadataDataObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

