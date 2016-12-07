# New-GClassroomCourseWork
## SYNOPSIS
Creates course work.
The resulting course work (and corresponding student submissions) are associated with the Developer Console project of the \[OAuth client ID\](https://support.google.com/cloud/answer/6158849) used to make the request.
Classroom API requests to modify course work and student submissions must be made with an OAuth client ID from the associated Developer Console project.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to access the requested course, create course work in the requested course, or for access errors.
* \`INVALID_ARGUMENT\` if the request is malformed.
* \`NOT_FOUND\` if the requested course does not exist.

## SYNTAX

```
New-GClassroomCourseWork [-CourseId] <String> [-CourseWorkBody] <CourseWork> [-GAuthId <String>] [-WhatIf]
 [-Confirm]
```

## DESCRIPTION
Creates course work.
The resulting course work (and corresponding student submissions) are associated with the Developer Console project of the \[OAuth client ID\](https://support.google.com/cloud/answer/6158849) used to make the request.
Classroom API requests to modify course work and student submissions must be made with an OAuth client ID from the associated Developer Console project.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to access the requested course, create course work in the requested course, or for access errors.
* \`INVALID_ARGUMENT\` if the request is malformed.
* \`NOT_FOUND\` if the requested course does not exist.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>New-GClassroomCourseWork -CourseId $SomeCourseIdString -CourseWorkBody $SomeCourseWorkObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CourseId
Identifier of the course.
This identifier can be either the Classroom-assigned identifier or an alias.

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

### -CourseWorkBody
Course work created by a teacher for students of the course.

```yaml
Type: CourseWork
Parameter Sets: (All)
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -GAuthId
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
Identifier of the course.
This identifier can be either the Classroom-assigned identifier or an alias.

### Google.Apis.Classroom.v1.Data.CourseWork
Course work created by a teacher for students of the course.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Create-GClassroomCourseWork)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

