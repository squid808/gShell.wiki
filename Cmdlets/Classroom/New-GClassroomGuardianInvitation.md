# New-GClassroomGuardianInvitation
## SYNOPSIS
Creates a guardian invitation, and sends an email to the guardian asking them to confirm that they are the student's guardian.
Once the guardian accepts the invitation, their \`state\` will change to \`COMPLETED\` and they will start receiving guardian notifications.
A \`Guardian\` resource will also be created to represent the active guardian.
The request object must have the \`student_id\` and \`invited_email_address\` fields set.
Failing to set these fields, or setting any other fields in the request, will result in an error.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the current user does not have permission to manage guardians, if the guardian in question has already rejected too many requests for that student, if guardians are not enabled for the domain in question, or for other access errors.
* \`RESOURCE_EXHAUSTED\` if the student or guardian has exceeded the guardian link limit.
* \`INVALID_ARGUMENT\` if the guardian email address is not valid (for example, if it is too long), or if the format of the student ID provided cannot be recognized (it is not an email address, nor a \`user_id\` from this API).
This error will also be returned if read-only fields are set, or if the \`state\` field is set to to a value other than \`PENDING\`.
* \`NOT_FOUND\` if the student ID provided is a valid student ID, but Classroom has no record of that student.
* \`ALREADY_EXISTS\` if there is already a pending guardian invitation for the student and \`invited_email_address\` provided, or if the provided \`invited_email_address\` matches the Google account of an existing \`Guardian\` for this user.

## SYNTAX

```
New-GClassroomGuardianInvitation [-StudentId] <String> [[-GuardianInvitationBody] <GuardianInvitation>]
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Creates a guardian invitation, and sends an email to the guardian asking them to confirm that they are the student's guardian.
Once the guardian accepts the invitation, their \`state\` will change to \`COMPLETED\` and they will start receiving guardian notifications.
A \`Guardian\` resource will also be created to represent the active guardian.
The request object must have the \`student_id\` and \`invited_email_address\` fields set.
Failing to set these fields, or setting any other fields in the request, will result in an error.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the current user does not have permission to manage guardians, if the guardian in question has already rejected too many requests for that student, if guardians are not enabled for the domain in question, or for other access errors.
* \`RESOURCE_EXHAUSTED\` if the student or guardian has exceeded the guardian link limit.
* \`INVALID_ARGUMENT\` if the guardian email address is not valid (for example, if it is too long), or if the format of the student ID provided cannot be recognized (it is not an email address, nor a \`user_id\` from this API).
This error will also be returned if read-only fields are set, or if the \`state\` field is set to to a value other than \`PENDING\`.
* \`NOT_FOUND\` if the student ID provided is a valid student ID, but Classroom has no record of that student.
* \`ALREADY_EXISTS\` if there is already a pending guardian invitation for the student and \`invited_email_address\` provided, or if the provided \`invited_email_address\` matches the Google account of an existing \`Guardian\` for this user.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>New-GClassroomGuardianInvitation -StudentId $SomeStudentIdString -GuardianInvitationBody $SomeGuardianInvitationObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -StudentId
ID of the student (in standard format)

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

### -GuardianInvitationBody
An invitation to become the guardian of a specified user, sent to a specified email address.

```yaml
Type: GuardianInvitation
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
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
ID of the student (in standard format)

### Google.Apis.Classroom.v1.Data.GuardianInvitation
An invitation to become the guardian of a specified user, sent to a specified email address.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GClassroomGuardianInvitation)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

