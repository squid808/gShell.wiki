# New-GDriveImageMediaMetadataDataLocationDataObj
## SYNOPSIS
Creates a new Drive API ImageMediaMetadataData.LocationData object.

## SYNTAX

```
New-GDriveImageMediaMetadataDataLocationDataObj [[-Altitude] <Double>] [[-Latitude] <Double>]
 [[-Longitude] <Double>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a ImageMediaMetadataData.LocationData object which may be required as a parameter for some other Cmdlets in the Drive API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Drive.v3.Data.ImageMediaMetadataData.LocationData

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDriveImageMediaMetadataDataLocationDataObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Altitude
The altitude stored in the image.

```yaml
Type: Double
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Latitude
The latitude stored in the image.

```yaml
Type: Double
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Longitude
The longitude stored in the image.

```yaml
Type: Double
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

### System.Double
The altitude stored in the image.

### System.Double
The latitude stored in the image.

### System.Double
The longitude stored in the image.

## OUTPUTS

### Google.Apis.Drive.v3.Data.File+ImageMediaMetadataData+LocationData

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDriveImageMediaMetadataData.LocationDataObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

