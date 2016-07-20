# New-GGmailLabel
## SYNOPSIS
Creates a new label.

## SYNTAX

```
New-GGmailLabel [-UserId] <String> [-LabelListVisibility] <LabelListVisibilityEnum>
 [-MessageListVisibility] <MessageListVisibilityEnum> [-Name] <String> [-TargetUserEmail <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Creates a new label.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GGmailLabel -UserId $SomeUserIdString -LabelBody $SomeLabelObj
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

### -LabelListVisibility
The visibility of the label in the label list in the Gmail web interface.

Possible values: labelHide, labelShow, labelShowIfUnread

```yaml
Type: LabelListVisibilityEnum
Parameter Sets: (All)
Aliases: 
Accepted values: labelHide, labelShow, labelShowIfUnread

Required: True
Position: 1
Default value: LabelHide
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MessageListVisibility
The visibility of the label in the message list in the Gmail web interface.

Possible values: hide, show

```yaml
Type: MessageListVisibilityEnum
Parameter Sets: (All)
Aliases: 
Accepted values: hide, show

Required: True
Position: 2
Default value: Hide
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Name
The display name of the label.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 3
Default value: 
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

### gShell.Cmdlets.Gmail.Users.Labels.LabelListVisibilityEnum
The visibility of the label in the label list in the Gmail web interface.

### gShell.Cmdlets.Gmail.Users.Labels.MessageListVisibilityEnum
The visibility of the label in the message list in the Gmail web interface.

### System.String
The display name of the label.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Gmail API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GGmailLabel)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

