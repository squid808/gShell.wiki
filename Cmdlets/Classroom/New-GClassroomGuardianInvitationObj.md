# New-GClassroomGuardianInvitationObj
## SYNOPSIS
Creates a new Classroom API GuardianInvitation object.

## SYNTAX

```
New-GClassroomGuardianInvitationObj [[-CreationTime] <String>] [[-InvitationId] <String>]
 [[-InvitedEmailAddress] <String>] [[-State] <String>] [[-StudentId] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a GuardianInvitation object which may be required as a parameter for some other Cmdlets in the Classroom API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Classroom.v1.Data.GuardianInvitation

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>New-GClassroomGuardianInvitationObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CreationTime
The time that this invitation was created.
Read-only.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -InvitationId
Unique identifier for this invitation.
Read-only.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -InvitedEmailAddress
Email address that the invitation was sent to.
This field is only visible to domain administrators.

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

### -State
The state that this invitation is in.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StudentId
ID of the student (in standard format)

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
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

### System.String
The time that this invitation was created.
Read-only.

### System.String
Unique identifier for this invitation.
Read-only.

### System.String
Email address that the invitation was sent to.
This field is only visible to domain administrators.

### System.String
The state that this invitation is in.

### System.String
ID of the student (in standard format)

## OUTPUTS

### Google.Apis.Classroom.v1.Data.GuardianInvitation

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GClassroomGuardianInvitationObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

