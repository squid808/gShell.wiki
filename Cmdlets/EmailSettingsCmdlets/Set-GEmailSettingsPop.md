# Set-GEmailSettingsPop

### [<font color="darkred">Warning: This API is deprecated and will be turned down on July 7, 2017. Migrate to the Gmail API as soon as possible to avoid disruptions to your application.</font>](https://developers.google.com/admin-sdk/email-settings/)

## SYNOPSIS
Update Google Mail POP settings.

## SYNTAX

```
Set-GEmailSettingsPop [-UserName] <String> [-Enable] <Boolean> [[-EnableFor] <PopEnableForEnum>]
 [[-Action] <PopActionEnum>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Update Google Mail POP settings.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GEmailSettingsPop -UserName $SomeUserNameString -Enable $SomeEnableBool
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserName
The target Google Apps user.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Enable
Whether to enable POP access.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: True
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -EnableFor
Whether to enable POP for all mail, or mail from now on.

Possible values: ALL_MAIL, MAIL_FROM_NOW_ON

```yaml
Type: PopEnableForEnum
Parameter Sets: (All)
Aliases: 
Accepted values: ALL_MAIL, MAIL_FROM_NOW_ON

Required: False
Position: 3
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Action
What Google Mail should do with its copy of the email after it is retrieved using POP.

Possible values: KEEP, ARCHIVE, DELETE

```yaml
Type: PopActionEnum
Parameter Sets: (All)
Aliases: 
Accepted values: KEEP, ARCHIVE, DELETE

Required: False
Position: 4
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Domain
{{Fill Domain Description}}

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

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Email Settings API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GEmailSettingsPop)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

