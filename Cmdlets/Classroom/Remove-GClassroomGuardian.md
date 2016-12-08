# Remove-GClassroomGuardian
## SYNOPSIS
Deletes a guardian.
The guardian will no longer receive guardian notifications and the guardian will no longer be accessible via the API.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to manage guardians for the student identified by the \`student_id\`, if guardians are not enabled for the domain in question, or for other access errors.
* \`INVALID_ARGUMENT\` if a \`student_id\` is specified, but its format cannot be recognized (it is not an email address, nor a \`student_id\` from the API).
* \`NOT_FOUND\` if Classroom cannot find any record of the given \`student_id\` or \`guardian_id\`, or if the guardian has already been disabled.

## SYNTAX

```
Remove-GClassroomGuardian [-StudentId] <String> [-GuardianId] <String> [-Force] [-GAuthId <String>] [-WhatIf]
 [-Confirm]
```

## DESCRIPTION
Deletes a guardian.
The guardian will no longer receive guardian notifications and the guardian will no longer be accessible via the API.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to manage guardians for the student identified by the \`student_id\`, if guardians are not enabled for the domain in question, or for other access errors.
* \`INVALID_ARGUMENT\` if a \`student_id\` is specified, but its format cannot be recognized (it is not an email address, nor a \`student_id\` from the API).
* \`NOT_FOUND\` if Classroom cannot find any record of the given \`student_id\` or \`guardian_id\`, or if the guardian has already been disabled.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>Remove-GClassroomGuardian -StudentId $SomeStudentIdString -GuardianId $SomeGuardianIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -StudentId
The student whose guardian is to be deleted.
One of the following: * the numeric identifier for the user * the email address of the user * the string literal \`"me"\`, indicating the requesting user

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

### -GuardianId
The \`id\` field from a \`Guardian\`.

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
A switch to run the cmdlet without prompting.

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
The student whose guardian is to be deleted.
One of the following: * the numeric identifier for the user * the email address of the user * the string literal \`"me"\`, indicating the requesting user

### System.String
The \`id\` field from a \`Guardian\`.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Remove-GClassroomGuardian)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

