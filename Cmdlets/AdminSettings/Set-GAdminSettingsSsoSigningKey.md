## Deprectiation Notice: The Admin Settings API is deprecated and is scheduled to be sunset on August 16, 2017. See the following URL for more information: https://developers.google.com/admin-sdk/admin-settings/

# Set-GAdminSettingsSsoSigningKey
## SYNOPSIS
Update the Single Sign-On signing key.

## SYNTAX

```
Set-GAdminSettingsSsoSigningKey [-SigningKey] <String> [-Domain <String>] [-GAuthId <String>] [-WhatIf]
 [-Confirm]
```

## DESCRIPTION
Update the Single Sign-On signing key.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GAdminSettingsSsoSigningKey -SigningKey $SomeSigningKeyString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -SigningKey
Your Base64-Encoded Public Key.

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

### -Domain
The target domain for this admin settings cmdlet.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: 
Accept pipeline input: True (ByPropertyName)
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
The target domain for this admin settings cmdlet.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Admin Settings API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GAdminSettingsSsoSigningKey)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

