# Set-GGmailThread
## SYNOPSIS
Modifies the labels applied to the thread.
This applies to all messages in the thread.

## SYNTAX

### modify (Default)
```
Set-GGmailThread [-UserId] <String> [-Id] <String> [[-AddLabelIds] <String[]>] [[-RemoveLabelIds] <String[]>]
 [-TargetUserEmail <String>] [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf]
 [-Confirm]
```

### untrash
```
Set-GGmailThread [-UserId] <String> [-Id] <String> [-Untrash] [-TargetUserEmail <String>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### trash
```
Set-GGmailThread [-UserId] <String> [-Id] <String> [-Trash] [-TargetUserEmail <String>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Modifies the labels applied to the thread.
This applies to all messages in the thread.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GGmailThread -UserId $SomeUserIdString -Id $SomeIdString -ModifyThreadRequestBody $SomeModifyThreadRequestObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Set-GGmailThread -UserId $SomeUserIdString -Id $SomeIdString -Trash
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 3  ----------
```
PS C:\> Set-GGmailThread -UserId $SomeUserIdString -Id $SomeIdString -Untrash
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserId
The user's email address.
The special value me can be used to indicate the authenticated user.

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

### -Id
The ID of the thread to modify.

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

### -AddLabelIds
A list of IDs of labels to add to this thread.

```yaml
Type: String[]
Parameter Sets: modify
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -RemoveLabelIds
A list of IDs of labels to remove from this thread.

```yaml
Type: String[]
Parameter Sets: modify
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Trash
Moves the specified thread to the trash.

```yaml
Type: SwitchParameter
Parameter Sets: trash
Aliases: 

Required: True
Position: 2
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Untrash
Removes the specified thread from the trash.

```yaml
Type: SwitchParameter
Parameter Sets: untrash
Aliases: 

Required: True
Position: 2
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TargetUserEmail
The email account to be targeted by the service account.

```yaml
Type: String
Parameter Sets: (All)
Aliases: ServiceAccountTarget

Required: False
Position: Named
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -StandardQueryParams
A Standard Query Parameters Object.

```yaml
Type: StandardQueryParameters
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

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

## INPUTS

### System.String
The user's email address.
The special value me can be used to indicate the authenticated user.

### System.String
The ID of the thread to modify.

### System.String[]
A list of IDs of labels to add to this thread.

### System.String[]
A list of IDs of labels to remove from this thread.

### System.Management.Automation.SwitchParameter
Moves the specified thread to the trash.

### System.Management.Automation.SwitchParameter
Removes the specified thread from the trash.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Gmail API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GGmailThread)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


