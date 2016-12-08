# New-GDriveFileId
## SYNOPSIS
Generates a set of file IDs which can be provided in create requests.

## SYNTAX

```
New-GDriveFileId [[-Count] <Int32>] [[-Space] <DriveIdSpaceEnum>] [-TargetUserEmail <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Generates a set of file IDs which can be provided in create requests.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDriveFileId
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Count
The number of IDs to return.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Space
The space in which the IDs can be used to create new files.
Supported values are 'drive' and 'appDataFolder'.

Possible values: drive, appDataFolder

```yaml
Type: DriveIdSpaceEnum
Parameter Sets: (All)
Aliases: 
Accepted values: drive, appDataFolder

Required: False
Position: 1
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

### System.Int32
The number of IDs to return.

### gShell.Cmdlets.Drive.DriveIdSpaceEnum
The space in which the IDs can be used to create new files.
Supported values are 'drive' and 'appDataFolder'.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDriveFileId)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

