# New-GClassroomFormObj
## SYNOPSIS
Creates a new Classroom API Form object.

## SYNTAX

```
New-GClassroomFormObj [[-FormUrl] <String>] [[-ResponseUrl] <String>] [[-ThumbnailUrl] <String>]
 [[-Title] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Form object which may be required as a parameter for some other Cmdlets in the Classroom API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Classroom.v1.Data.Form

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>New-GClassroomFormObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -FormUrl
URL of the form.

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

### -ResponseUrl
URL of the form responses document.
Only set if respsonses have been recorded and only when the requesting user is an editor of the form.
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

### -ThumbnailUrl
URL of a thumbnail image of the Form.
Read-only.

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

### -Title
Title of the Form.
Read-only.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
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
URL of the form.

### System.String
URL of the form responses document.
Only set if respsonses have been recorded and only when the requesting user is an editor of the form.
Read-only.

### System.String
URL of a thumbnail image of the Form.
Read-only.

### System.String
Title of the Form.
Read-only.

## OUTPUTS

### Google.Apis.Classroom.v1.Data.Form

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GClassroomFormObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

