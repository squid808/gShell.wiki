# New-GClassroomAssignmentSubmissionObj
## SYNOPSIS
Creates a new Classroom API AssignmentSubmission object.

## SYNTAX

```
New-GClassroomAssignmentSubmissionObj
 [[-Attachments] <System.Collections.Generic.IList`1[Google.Apis.Classroom.v1.Data.Attachment]>] [-WhatIf]
 [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a AssignmentSubmission object which may be required as a parameter for some other Cmdlets in the Classroom API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Classroom.v1.Data.AssignmentSubmission

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>New-GClassroomAssignmentSubmissionObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Attachments
Attachments added by the student.
Drive files that correspond to materials with a share mode of SUBMISSION_COPY may not exist yet if the student has not accessed the assignment in Classroom.
Some attachment metadata is only populated if the requesting user has permission to access it.
Identifier and alternate_link fields are available, but others (e.g.
title) may not be.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Classroom.v1.Data.Attachment]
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

### System.Collections.Generic.IList`1[[Google.Apis.Classroom.v1.Data.Attachment, gShell, Version=0.9.7.0, Culture=neutral, PublicKeyToken=null]]
Attachments added by the student.
Drive files that correspond to materials with a share mode of SUBMISSION_COPY may not exist yet if the student has not accessed the assignment in Classroom.
Some attachment metadata is only populated if the requesting user has permission to access it.
Identifier and alternate_link fields are available, but others (e.g.
title) may not be.

## OUTPUTS

### Google.Apis.Classroom.v1.Data.AssignmentSubmission

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GClassroomAssignmentSubmissionObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

