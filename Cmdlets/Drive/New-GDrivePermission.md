# New-GDrivePermission
## SYNOPSIS
Creates a permission for a file.

## SYNTAX

```
New-GDrivePermission [-FileId] <String> [[-PermissionBody] <Permission>] [[-EmailMessage] <String>]
 [[-SendNotificationEmail] <Boolean>] [[-TransferOwnership] <Boolean>] [-TargetUserEmail <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Creates a permission for a file.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDrivePermission -FileId $SomeFileIdString -PermissionBody $SomePermissionObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -FileId
The ID of the file.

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

### -PermissionBody
A permission for a file.
A permission grants a user, group, domain or the world access to a file or a folder hierarchy.

```yaml
Type: Permission
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -EmailMessage
A custom message to include in the notification email.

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

### -SendNotificationEmail
Whether to send a notification email when sharing to users or groups.
This defaults to true for users and groups, and is not allowed for other requests.
It must not be disabled for ownership transfers.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TransferOwnership
Whether to transfer ownership to the specified user and downgrade the current owner to a writer.
This parameter is required as an acknowledgement of the side effect.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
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
The ID of the file.

### Google.Apis.Drive.v3.Data.Permission
A permission for a file.
A permission grants a user, group, domain or the world access to a file or a folder hierarchy.

### System.String
A custom message to include in the notification email.

### System.Boolean
Whether to send a notification email when sharing to users or groups.
This defaults to true for users and groups, and is not allowed for other requests.
It must not be disabled for ownership transfers.

### System.Boolean
Whether to transfer ownership to the specified user and downgrade the current owner to a writer.
This parameter is required as an acknowledgement of the side effect.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDrivePermission)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

