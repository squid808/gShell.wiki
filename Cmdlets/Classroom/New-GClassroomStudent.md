# New-GClassroomStudent
## SYNOPSIS
Adds a user as a student of a course.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to create students in this course or for access errors.
* \`NOT_FOUND\` if the requested course ID does not exist.
* \`FAILED_PRECONDITION\` if the requested user's account is disabled, for the following request errors: * CourseMemberLimitReached * CourseNotModifiable * UserGroupsMembershipLimitReached * \`ALREADY_EXISTS\` if the user is already a student or teacher in the course.

## SYNTAX

```
New-GClassroomStudent [-CourseId] <String> [[-StudentBody] <Student>] [[-EnrollmentCode] <String>]
 [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Adds a user as a student of a course.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to create students in this course or for access errors.
* \`NOT_FOUND\` if the requested course ID does not exist.
* \`FAILED_PRECONDITION\` if the requested user's account is disabled, for the following request errors: * CourseMemberLimitReached * CourseNotModifiable * UserGroupsMembershipLimitReached * \`ALREADY_EXISTS\` if the user is already a student or teacher in the course.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GClassroomStudent -CourseId $SomeCourseIdString -StudentBody $SomeStudentObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CourseId
Identifier of the course to create the student in.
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

### -StudentBody
Student in a course.

```yaml
Type: Student
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -EnrollmentCode
Enrollment code of the course to create the student in.
This code is required if userId corresponds to the requesting user; it may be omitted if the requesting user has administrative permissions to create students for any user.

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

### System.String
Identifier of the course to create the student in.
This identifier can be either the Classroom-assigned identifier or an alias.

### Google.Apis.Classroom.v1.Data.Student
Student in a course.

### System.String
Enrollment code of the course to create the student in.
This code is required if userId corresponds to the requesting user; it may be omitted if the requesting user has administrative permissions to create students for any user.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GClassroomStudent)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

