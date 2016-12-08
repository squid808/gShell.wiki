# Set-GAdminSettingsEmailGateway

### [<font color="darkred">Warning: The Admin Settings API is deprecated and is scheduled to be sunset on August 16, 2017.</font>](https://developers.google.com/admin-sdk/admin-settings/)

## SYNOPSIS
Update outbound email gateway settings.

## SYNTAX

```
Set-GAdminSettingsEmailGateway [-SmartHost] <String> [-SmtpMode] <GatewaySmtpModeEnum> [-Domain <String>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
Update outbound email gateway settings.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GAdminSettingsEmailGateway -SmartHost $SomeSmartHostString -SmtpMode SMTP
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -SmartHost
Either the IP address or hostname of your SMTP server.
Google Apps routes outgoing mail to this server.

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

### -SmtpMode
The default value is SMTP.
Another value, SMTP_TLS, secures a connection with TLS when delivering the message.

Possible values: SMTP, SMTP_TLS

```yaml
Type: GatewaySmtpModeEnum
Parameter Sets: (All)
Aliases: 
Accepted values: SMTP, SMTP_TLS

Required: True
Position: 0
Default value: SMTP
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

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Admin Settings API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GAdminSettingsEmailGateway)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

