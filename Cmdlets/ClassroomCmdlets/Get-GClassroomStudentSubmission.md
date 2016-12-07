# Get-GClassroomStudentSubmission
## SYNOPSIS
Returns one or more student submission.
* \`PERMISSION_DENIED\` if the requesting user is not permitted to access the requested course, course work, or student submission or for access errors.
* \`INVALID_ARGUMENT\` if the request is malformed.
* \`NOT_FOUND\` if the requested course, course work, or student submission does not exist.

## SYNTAX

### one (Default)
```
Get-GClassroomStudentSubmission [-CourseId] <String> [-CourseWorkId] <String> [-Id] <String>
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### list
```
Get-GClassroomStudentSubmission [-CourseId] <String> [-CourseWorkId] <String> [[-UserId] <String>]
 [[-States] <StatesEnum>] [[-Late] <LateEnum>] [[-PageSize] <Int32>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Returns one or more student submission.
* \`PERMISSION_DENIED\` if the requesting user is not permitted to access the requested course, course work, or student submission or for access errors.
* \`INVALID_ARGUMENT\` if the request is malformed.
* \`NOT_FOUND\` if the requested course, course work, or student submission does not exist.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>Get-GClassroomStudentSubmission -CourseId $SomeCourseIdString -CourseWorkId $SomeCourseWorkIdString -Id $SomeIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\>Get-GClassroomStudentSubmission -CourseId $SomeCourseIdString -CourseWorkId $SomeCourseWorkIdString -All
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

### -CourseWorkId
Identifier of the course work.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Id
Identifier of the student submission.

```yaml
Type: String
Parameter Sets: one
Aliases: 

Required: True
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -UserId
Optional argument to restrict returned student work to those owned by the student with the specified identifier.
The identifier can be one of the following: * the numeric identifier for the user * the email address of the user * the string literal \`"me"\`, indicating the requesting user

```yaml
Type: String
Parameter Sets: list
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -States
Requested submission states.
If specified, returned student submissions match one of the specified submission states.

Possible values: SUBMISSIONSTATEUNSPECIFIED, NEW__, CREATED, TURNEDIN, RETURNED, RECLAIMEDBYSTUDENT

```yaml
Type: StatesEnum
Parameter Sets: list
Aliases: 
Accepted values: SUBMISSIONSTATEUNSPECIFIED, NEW__, CREATED, TURNEDIN, RETURNED, RECLAIMEDBYSTUDENT

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Late
Requested lateness value.
If specified, returned student submissions are restricted by the requested value.
If unspecified, submissions are returned regardless of \`late\` value.

Possible values: LATEVALUESUNSPECIFIED, LATEONLY, NOTLATEONLY

```yaml
Type: LateEnum
Parameter Sets: list
Aliases: 
Accepted values: LATEVALUESUNSPECIFIED, LATEONLY, NOTLATEONLY

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -PageSize
Maximum number of items to return.
Zero or unspecified indicates that the server may assign a maximum.
The server may return fewer than the specified number of results.

```yaml
Type: Int32
Parameter Sets: list
Aliases: 

Required: False
Position: 5
Default value: 
Accept pipeline input: True (ByPropertyName)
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

### System.String
Identifier of the course work.

### System.String
Identifier of the student submission.

### System.String
Optional argument to restrict returned student work to those owned by the student with the specified identifier.
The identifier can be one of the following: * the numeric identifier for the user * the email address of the user * the string literal \`"me"\`, indicating the requesting user

### Google.Apis.Classroom.v1.CoursesResource+CourseWorkResource+StudentSubmissionsResource+ListRequest+StatesEnum
Requested submission states.
If specified, returned student submissions match one of the specified submission states.

### Google.Apis.Classroom.v1.CoursesResource+CourseWorkResource+StudentSubmissionsResource+ListRequest+LateEnum
Requested lateness value.
If specified, returned student submissions are restricted by the requested value.
If unspecified, submissions are returned regardless of \`late\` value.

### System.Int32
Maximum number of items to return.
Zero or unspecified indicates that the server may assign a maximum.
The server may return fewer than the specified number of results.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GClassroomStudentSubmission)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

