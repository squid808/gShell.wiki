# New-GClassroomCourse
## SYNOPSIS
Creates a course.
The user specified in \`ownerId\` is the owner of the created course and added as a teacher.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to create courses or for access errors.
* \`NOT_FOUND\` if the primary teacher is not a valid user.
* \`FAILED_PRECONDITION\` if the course owner's account is disabled or for the following request errors: * UserGroupsMembershipLimitReached * \`ALREADY_EXISTS\` if an alias was specified in the \`id\` and already exists.

## SYNTAX

```
New-GClassroomCourse [[-CourseBody] <Course>] [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf]
 [-Confirm]
```

## DESCRIPTION
Creates a course.
The user specified in \`ownerId\` is the owner of the created course and added as a teacher.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to create courses or for access errors.
* \`NOT_FOUND\` if the primary teacher is not a valid user.
* \`FAILED_PRECONDITION\` if the course owner's account is disabled or for the following request errors: * UserGroupsMembershipLimitReached * \`ALREADY_EXISTS\` if an alias was specified in the \`id\` and already exists.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GClassroomCourse -CourseBody $SomeCourseObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CourseBody
A Course in Classroom.

```yaml
Type: Course
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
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

### Google.Apis.Classroom.v1.Data.Course
A Course in Classroom.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GClassroomCourse)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

