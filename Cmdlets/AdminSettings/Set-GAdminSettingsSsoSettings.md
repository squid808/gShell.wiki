# Set-GAdminSettingsSsoSettings

### [<font color="darkred">Warning: The Admin Settings API is deprecated and is scheduled to be sunset on August 16, 2017.</font>](https://developers.google.com/admin-sdk/admin-settings/)

## SYNOPSIS
Update the Single Sign-On settings.

## SYNTAX

```
Set-GAdminSettingsSsoSettings [-SamlSignonUri] <String> [-SamlLogoutUri] <String> [-ChangePasswordUri] <String>
 [-EnableSSO] <Boolean> [-SsoWhitelist] <String> [-UseDomainSpecificIssuer] <Boolean> [-Domain <String>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
Update the Single Sign-On settings.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GAdminSettingsSsoSettings -SamlSignonUri $SomeSamlSignonUriString -SamlLogoutUri $SomeSamlLogoutUriString
                -UseDomainSpecificIssuer $SomeUseDomainSpecificIssuerBool -ChangePasswordUri $SomeChangePasswordUriString -EnableSSO
                $SomeEnableSSOBool -SsoWhitelist $SomeSsoWhitelistString -UseDomainSpecificIssuer $SomeUseDomainSpecificIssuerBool
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -SamlSignonUri
The identity provider's URL where Google Apps sends the SAML request for user authentication.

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

### -SamlLogoutUri
The address that users will be sent to when they log out of the web application.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ChangePasswordUri
The address that users will be sent to when they want to change their SSO password for the web application.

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

### -EnableSSO
Enable SAML-based SSO for this domain.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: True
Position: 4
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SsoWhitelist
A network mask IP address in Classless Inter-Domain Routing (CIDR) format.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 5
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -UseDomainSpecificIssuer
A domain specific issuer used in the SAML request to the identity provider.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: True
Position: 6
Default value: False
Accept pipeline input: True (ByPropertyName)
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
The identity provider's URL where Google Apps sends the SAML request for user authentication.

### System.String
The address that users will be sent to when they log out of the web application.

### System.String
The address that users will be sent to when they want to change their SSO password for the web application.

### System.Boolean
Enable SAML-based SSO for this domain.

### System.String
A network mask IP address in Classless Inter-Domain Routing (CIDR) format.

### System.Boolean
A domain specific issuer used in the SAML request to the identity provider.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Admin Settings API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GAdminSettingsSsoSettings)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

