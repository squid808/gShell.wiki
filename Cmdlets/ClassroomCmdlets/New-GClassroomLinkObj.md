# New-GClassroomLinkObj
## SYNOPSIS
Creates a new Classroom API Link object.

## SYNTAX

```
New-GClassroomLinkObj [[-ThumbnailUrl] <String>] [[-Title] <String>] [[-Url] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Link object which may be required as a parameter for some other Cmdlets in the Classroom API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Classroom.v1.Data.Link

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>New-GClassroomLinkObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -ThumbnailUrl
URL of a thumbnail image of the target URL.
Read-only.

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

### -Title
Title of the target of the URL.
Read-only.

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

### -Url
URL to link to.
This must be a valid UTF-8 string containing between 1 and 2024 characters.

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
URL of a thumbnail image of the target URL.
Read-only.

### System.String
Title of the target of the URL.
Read-only.

### System.String
URL to link to.
This must be a valid UTF-8 string containing between 1 and 2024 characters.

## OUTPUTS

### Google.Apis.Classroom.v1.Data.Link

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GClassroomLinkObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

