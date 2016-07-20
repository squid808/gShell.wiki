# New-GDriveUserObj
## SYNOPSIS
Creates a new Drive API User object.

## SYNTAX

```
New-GDriveUserObj [[-DisplayName] <String>] [[-EmailAddress] <String>] [[-Me] <Boolean>]
 [[-PermissionId] <String>] [[-PhotoLink] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a User object which may be required as a parameter for some other Cmdlets in the Drive API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Drive.v3.Data.User

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDriveUserObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -DisplayName
A plain text displayable name for this user.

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

### -EmailAddress
The email address of the user.
This may not be present in certain contexts if the user has not made their email address visible to the requester.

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

### -Me
Whether this user is the requesting user.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -PermissionId
The user's ID as visible in Permission resources.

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

### -PhotoLink
A link to the user's profile photo, if available.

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
A plain text displayable name for this user.

### System.String
The email address of the user.
This may not be present in certain contexts if the user has not made their email address visible to the requester.

### System.Boolean
Whether this user is the requesting user.

### System.String
The user's ID as visible in Permission resources.

### System.String
A link to the user's profile photo, if available.

## OUTPUTS

### Google.Apis.Drive.v3.Data.User

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDriveUserObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

