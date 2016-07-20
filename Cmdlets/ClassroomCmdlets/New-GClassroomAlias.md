# New-GClassroomAlias
## SYNOPSIS
Creates an alias for a course.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to create the alias or for access errors.
* \`NOT_FOUND\` if the course does not exist.
* \`ALREADY_EXISTS\` if the alias already exists.

## SYNTAX

```
New-GClassroomAlias [-CourseId] <String> [[-CourseAliasBody] <CourseAlias>] [-TargetUserEmail <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Creates an alias for a course.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to create the alias or for access errors.
* \`NOT_FOUND\` if the course does not exist.
* \`ALREADY_EXISTS\` if the alias already exists.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GClassroomAlias -CourseId $SomeCourseIdString -CourseAliasBody $SomeCourseAliasObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -CourseId
Identifier of the course to alias.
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

### -CourseAliasBody
Alternative identifier for a course.
An alias uniquely identifies a course.
It must be unique within one of the following scopes: * domain: A domain-scoped alias is visible to all users within the alias creator's domain and can be created only by a domain admin.
A domain-scoped alias is often used when a course has an identifier external to Classroom.
* project: A project-scoped alias is visible to any request from an application using the Developer Console project ID that created the alias and can be created by any project.
A project-scoped alias is often used when an application has alternative identifiers.
A random value can also be used to avoid duplicate courses in the event of transmission failures, as retrying a request will return \`ALREADY_EXISTS\` if a previous one has succeeded.

```yaml
Type: CourseAlias
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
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
Identifier of the course to alias.
This identifier can be either the Classroom-assigned identifier or an alias.

### Google.Apis.Classroom.v1.Data.CourseAlias
Alternative identifier for a course.
An alias uniquely identifies a course.
It must be unique within one of the following scopes: * domain: A domain-scoped alias is visible to all users within the alias creator's domain and can be created only by a domain admin.
A domain-scoped alias is often used when a course has an identifier external to Classroom.
* project: A project-scoped alias is visible to any request from an application using the Developer Console project ID that created the alias and can be created by any project.
A project-scoped alias is often used when an application has alternative identifiers.
A random value can also be used to avoid duplicate courses in the event of transmission failures, as retrying a request will return \`ALREADY_EXISTS\` if a previous one has succeeded.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GClassroomAlias)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

