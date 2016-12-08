# New-GClassroomCourseMaterialSetObj
## SYNOPSIS
Creates a new Classroom API CourseMaterialSet object.

## SYNTAX

```
New-GClassroomCourseMaterialSetObj
 [[-Materials] <System.Collections.Generic.IList`1[Google.Apis.Classroom.v1.Data.CourseMaterial]>]
 [[-Title] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a CourseMaterialSet object which may be required as a parameter for some other Cmdlets in the Classroom API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Classroom.v1.Data.CourseMaterialSet

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>New-GClassroomCourseMaterialSetObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Materials
Materials attached to this set.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Classroom.v1.Data.CourseMaterial]
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Title
Title for this set.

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

### System.Collections.Generic.IList`1[[Google.Apis.Classroom.v1.Data.CourseMaterial, gShell, Version=0.9.7.0, Culture=neutral, PublicKeyToken=null]]
Materials attached to this set.

### System.String
Title for this set.

## OUTPUTS

### Google.Apis.Classroom.v1.Data.CourseMaterialSet

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GClassroomCourseMaterialSetObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

