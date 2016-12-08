# New-GDriveContentHintsDataThumbnailDataObj
## SYNOPSIS
Creates a new Drive API ContentHintsData.ThumbnailData object.

## SYNTAX

```
New-GDriveContentHintsDataThumbnailDataObj [[-Image] <String>] [[-MimeType] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a ContentHintsData.ThumbnailData object which may be required as a parameter for some other Cmdlets in the Drive API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Drive.v3.Data.ContentHintsData.ThumbnailData

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDriveContentHintsDataThumbnailDataObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Image
The thumbnail data encoded with URL-safe Base64 (RFC 4648 section 5).

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MimeType
The MIME type of the thumbnail.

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
The thumbnail data encoded with URL-safe Base64 (RFC 4648 section 5).

### System.String
The MIME type of the thumbnail.

## OUTPUTS

### Google.Apis.Drive.v3.Data.File+ContentHintsData+ThumbnailData

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDriveContentHintsData.ThumbnailDataObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

