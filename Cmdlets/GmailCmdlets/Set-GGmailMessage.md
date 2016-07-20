# Set-GGmailMessage
## SYNOPSIS

## SYNTAX

### modify (Default)
```
Set-GGmailMessage [-UserId] <String> [-Id] <String> [[-AddLabelIds] <String[]>] [[-RemoveLabelIds] <String[]>]
 [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

### trash
```
Set-GGmailMessage [-UserId] <String> [-Id] <String> [-Trash] [-TargetUserEmail <String>] [-Domain <String>]
 [-WhatIf] [-Confirm]
```

### untrash
```
Set-GGmailMessage [-UserId] <String> [-Id] <String> [-Untrash] [-TargetUserEmail <String>] [-Domain <String>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
{{Fill in the Description}}

## EXAMPLES

### Example 1
```
PS C:\>  {{ Add example code here }}
```

{{ Add example description here }}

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
The ID of the message to modify.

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
A list of IDs of labels to add to this message.

```yaml
Type: String[]
Parameter Sets: modify
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -RemoveLabelIds
A list IDs of labels to remove from this message.

```yaml
Type: String[]
Parameter Sets: modify
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Trash
Moves the specified message to the trash.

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
Removes the specified message from the trash.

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
{{Fill TargetUserEmail Description}}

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
The user's email address.
The special value me can be used to indicate the authenticated user.

### System.String
The ID of the message to modify.

### System.String[]
A list of IDs of labels to add to this message.

### System.String[]
A list IDs of labels to remove from this message.

### System.Management.Automation.SwitchParameter
Moves the specified message to the trash.

### System.Management.Automation.SwitchParameter
Removes the specified message from the trash.

## OUTPUTS

## NOTES

## RELATED LINKS

