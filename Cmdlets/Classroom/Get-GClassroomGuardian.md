# Get-GClassroomGuardian
## SYNOPSIS
Returns a specific guardian, or a list of guardians that the requesting user is permitted to view, restricted to those that match the request.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to view guardian information for the student identified by the \`student_id\`, if guardians are not enabled for the domain in question, or for other access errors.
* \`INVALID_ARGUMENT\` if a \`student_id\` is specified, but its format cannot be recognized (it is not an email address, nor a \`student_id\` from the API, nor the literal string \`me\`).
* \`NOT_FOUND\` if Classroom cannot find any record of the given student or \`guardian_id\`, or if the guardian has been disabled.

## SYNTAX

### one (Default)
```
Get-GClassroomGuardian [-StudentId] <String> [-GuardianId] <String> [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### list
```
Get-GClassroomGuardian [-StudentId] <String> [[-InvitedEmailAddress] <String>] [[-PageSize] <Int32>]
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Returns a specific guardian, or a list of guardians that the requesting user is permitted to view, restricted to those that match the request.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to view guardian information for the student identified by the \`student_id\`, if guardians are not enabled for the domain in question, or for other access errors.
* \`INVALID_ARGUMENT\` if a \`student_id\` is specified, but its format cannot be recognized (it is not an email address, nor a \`student_id\` from the API, nor the literal string \`me\`).
* \`NOT_FOUND\` if Classroom cannot find any record of the given student or \`guardian_id\`, or if the guardian has been disabled.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>Get-GClassroomGuardian -StudentId $SomeStudentIdString -GuardianId $SomeGuardianIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\>Get-GClassroomGuardian -StudentId $SomeStudentIdString -All
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -StudentId
The student whose guardian is being requested.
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
Parameter Sets: one
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -InvitedEmailAddress
Filter results by the email address that the original invitation was sent to, resulting in this guardian link.
This filter can only be used by domain administrators.

```yaml
Type: String
Parameter Sets: list
Aliases: 

Required: False
Position: 1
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
Position: 2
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
The student whose guardian is being requested.
One of the following: * the numeric identifier for the user * the email address of the user * the string literal \`"me"\`, indicating the requesting user

### System.String
The \`id\` field from a \`Guardian\`.

### System.String
Filter results by the email address that the original invitation was sent to, resulting in this guardian link.
This filter can only be used by domain administrators.

### System.Int32
Maximum number of items to return.
Zero or unspecified indicates that the server may assign a maximum.
The server may return fewer than the specified number of results.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GClassroomGuardian)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

