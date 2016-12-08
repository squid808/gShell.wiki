# Get-GClassroomAlias
## SYNOPSIS
Returns a list of aliases for a course.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to access the course or for access errors.
* \`NOT_FOUND\` if the course does not exist.

## SYNTAX

```
Get-GClassroomAlias [-CourseId] <String> [[-PageSize] <Int32>] [-TargetUserEmail <String>] [-Domain <String>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
Returns a list of aliases for a course.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to access the course or for access errors.
* \`NOT_FOUND\` if the course does not exist.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GClassroomAlias -CourseId $SomeCourseIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CourseId
The identifier of the course.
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

### -PageSize
Maximum number of items to return.
Zero or unspecified indicates that the server may assign a maximum.
The server may return fewer than the specified number of results.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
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
The identifier of the course.
This identifier can be either the Classroom-assigned identifier or an alias.

### System.Int32
Maximum number of items to return.
Zero or unspecified indicates that the server may assign a maximum.
The server may return fewer than the specified number of results.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GClassroomAlias)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

