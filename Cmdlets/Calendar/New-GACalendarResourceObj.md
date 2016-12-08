# New-GACalendarResourceObj
## SYNOPSIS
Creates a new Directory API CalendarResource object.

## SYNTAX

```
New-GACalendarResourceObj [[-Etags] <String>] [[-ResourceDescription] <String>] [[-ResourceEmail] <String>]
 [[-ResourceId] <String>] [[-ResourceName] <String>] [[-ResourceType] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a CalendarResource object which may be required as a parameter for some other Cmdlets in the Directory API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.admin.Directory.directory_v1.Data.CalendarResource

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GACalendarResourceObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Etags
ETag of the resource.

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

### -ResourceDescription
The brief description of the calendar resource.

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

### -ResourceEmail
The read-only email ID for the calendar resource.
Generated as part of creating a new calendar resource.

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

### -ResourceId
The unique ID for the calendar resource.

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

### -ResourceName
The name of the calendar resource.
For example, Training Room 1A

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

### -ResourceType
The type of the calendar resource.
Used for grouping resources in the calendar user interface.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 5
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
ETag of the resource.

### System.String
The brief description of the calendar resource.

### System.String
The read-only email ID for the calendar resource.
Generated as part of creating a new calendar resource.

### System.String
The unique ID for the calendar resource.

### System.String
The name of the calendar resource.
For example, Training Room 1A

### System.String
The type of the calendar resource.
Used for grouping resources in the calendar user interface.

## OUTPUTS

### Google.Apis.admin.Directory.directory_v1.Data.CalendarResource

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GACalendarResourceObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

