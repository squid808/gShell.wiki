# New-GDriveFileCapabilitiesDataObj
## SYNOPSIS
Creates a new Drive API File.CapabilitiesData object.

## SYNTAX

```
New-GDriveFileCapabilitiesDataObj [[-CanComment] <Boolean>] [[-CanCopy] <Boolean>] [[-CanEdit] <Boolean>]
 [[-CanReadRevisions] <Boolean>] [[-CanShare] <Boolean>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a File.CapabilitiesData object which may be required as a parameter for some other Cmdlets in the Drive API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Drive.v3.Data.File.CapabilitiesData

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDriveFileCapabilitiesDataObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CanComment
Whether the user can comment on the file.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CanCopy
Whether the user can copy the file.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CanEdit
Whether the user can edit the file's content.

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

### -CanReadRevisions
Whether the current user has read access to the Revisions resource of the file.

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

### -CanShare
Whether the user can modify the file's permissions and sharing settings.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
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

### System.Boolean
Whether the user can comment on the file.

### System.Boolean
Whether the user can copy the file.

### System.Boolean
Whether the user can edit the file's content.

### System.Boolean
Whether the current user has read access to the Revisions resource of the file.

### System.Boolean
Whether the user can modify the file's permissions and sharing settings.

## OUTPUTS

### Google.Apis.Drive.v3.Data.File+CapabilitiesData

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDriveFile.CapabilitiesDataObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

