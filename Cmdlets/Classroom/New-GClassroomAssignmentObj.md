# New-GClassroomAssignmentObj
## SYNOPSIS
Creates a new Classroom API Assignment object.

## SYNTAX

```
New-GClassroomAssignmentObj [[-StudentWorkFolder] <DriveFolder>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Assignment object which may be required as a parameter for some other Cmdlets in the Classroom API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Classroom.v1.Data.Assignment

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>New-GClassroomAssignmentObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -StudentWorkFolder
Drive folder where attachments from student submissions are placed.
This is only populated for course teachers.

```yaml
Type: DriveFolder
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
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

### Google.Apis.Classroom.v1.Data.DriveFolder
Drive folder where attachments from student submissions are placed.
This is only populated for course teachers.

## OUTPUTS

### Google.Apis.Classroom.v1.Data.Assignment

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GClassroomAssignmentObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

