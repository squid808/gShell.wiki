# Set-GClassroomStudentSubmissionAttachment
## SYNOPSIS
Modifies attachments of student submission.
Attachments may only be added to student submissions whose type is \`ASSIGNMENT\`.
This request must be made by the Developer Console project of the \[OAuth client ID\](https://support.google.com/cloud/answer/6158849) used to create the corresponding course work item.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to access the requested course or course work, if the user is not permitted to modify attachments on the requested student submission, or for access errors.
* \`INVALID_ARGUMENT\` if the request is malformed.
* \`NOT_FOUND\` if the requested course, course work, or student submission does not exist.

## SYNTAX

```
Set-GClassroomStudentSubmissionAttachment [-CourseId] <String> [-CourseWorkId] <String> [-Id] <String>
 [-AddAttachments] <Attachment[]> [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
Modifies attachments of student submission.
Attachments may only be added to student submissions whose type is \`ASSIGNMENT\`.
This request must be made by the Developer Console project of the \[OAuth client ID\](https://support.google.com/cloud/answer/6158849) used to create the corresponding course work item.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to access the requested course or course work, if the user is not permitted to modify attachments on the requested student submission, or for access errors.
* \`INVALID_ARGUMENT\` if the request is malformed.
* \`NOT_FOUND\` if the requested course, course work, or student submission does not exist.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GClassroomStudentSubmissionAttachment -CourseId $SomeCourseIdString -CourseWorkId $SomeCourseWorkIdString -Id $SomeIdString -AddAttachments $SomeAddAttachmentsObj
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
Parameter Sets: (All)
Aliases: 

Required: True
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -AddAttachments
Attachments to add.
A student submission may not have more than 20 attachments.
This may only contain link attachments.

```yaml
Type: Attachment[]
Parameter Sets: (All)
Aliases: 

Required: True
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
A Standard Query Parameters Object.

```yaml
Type: StandardQueryParameters
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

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

## INPUTS

### System.String
Identifier of the course.
This identifier can be either the Classroom-assigned identifier or an alias.

### System.String
Identifier of the course work.

### System.String
Identifier of the student submission.

### Google.Apis.Classroom.v1.Data.Attachment[]
Attachments to add.
A student submission may not have more than 20 attachments.
This may only contain link attachments.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GClassroomStudentSubmissionAttachment)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


