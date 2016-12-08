# Remove-GClassroomTeacher
## SYNOPSIS
Deletes a teacher of a course.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to delete teachers of this course or for access errors.
* \`NOT_FOUND\` if no teacher of this course has the requested ID or if the course does not exist.
* \`FAILED_PRECONDITION\` if the requested ID belongs to the primary teacher of this course.

## SYNTAX

```
Remove-GClassroomTeacher [-CourseId] <String> [-UserId] <String> [-Force] [-TargetUserEmail <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Deletes a teacher of a course.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to delete teachers of this course or for access errors.
* \`NOT_FOUND\` if no teacher of this course has the requested ID or if the course does not exist.
* \`FAILED_PRECONDITION\` if the requested ID belongs to the primary teacher of this course.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Remove-GClassroomTeacher -CourseId $SomeCourseIdString -UserId $SomeUserIdString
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

### -UserId
Identifier of the teacher to delete.
The identifier can be one of the following: * the numeric identifier for the user * the email address of the user * the string literal \`"me"\`, indicating the requesting user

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

### -Force
A switch to run the cmdlet without prompting

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: False
Accept pipeline input: False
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
Identifier of the course.
This identifier can be either the Classroom-assigned identifier or an alias.

### System.String
Identifier of the teacher to delete.
The identifier can be one of the following: * the numeric identifier for the user * the email address of the user * the string literal \`"me"\`, indicating the requesting user

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Remove-GClassroomTeacher)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

