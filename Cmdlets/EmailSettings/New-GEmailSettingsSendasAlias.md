# New-GEmailSettingsSendasAlias

### [<font color="darkred">Warning: This API is deprecated and will be turned down on July 7, 2017. Migrate to the Gmail API as soon as possible to avoid disruptions to your application.</font>](https://developers.google.com/admin-sdk/email-settings/)

## SYNOPSIS
Create a Google Mail send-as alias.

## SYNTAX

```
New-GEmailSettingsSendasAlias [-UserName] <String> [-Name] <String> [-Address] <String> [[-ReplyTo] <String>]
 [[-MakeDefault] <Boolean>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Create a Google Mail send-as alias.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GEmailSettingsSendasAlias -UserName $SomeUserNameString -Name $SomeNameString -Address $SomeAddressString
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

### -Name
The name that will appear in the "From" field for this user.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 2
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Address
The email address that appears as the origination address for emails sent by this user.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 3
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -ReplyTo
If set, this address will be included as the reply-to address in emails sent using the alias.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -MakeDefault
If set to true, this alias will be become the new default alias to send-as for this user.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 5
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

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GEmailSettingsSendasAlias)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

