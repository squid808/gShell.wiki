## Deprectiation Notice: The Email Settings API is deprecated and will be turned off on July 7, 2017. Migrate to the Gmail API as soon as possible to avoid disruptions to your application. See the following URL for more information: https://developers.google.com/admin-sdk/email-settings/

# Remove-GEmailSettingsDelegation
## SYNOPSIS
Remove a Gmail delegate.

## SYNTAX

```
Remove-GEmailSettingsDelegation [-UserName] <String> [-DelegateEmail] <String> [-Force] [-Domain <String>]
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Remove a Gmail delegate.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Remove-GEmailSettingsDelegation -UserName $SomeUserNameString -DelegateEmail $SomeDelegateEmailString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserName
The name used in the primary email address.
or a user alias of the user granting access.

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

### -DelegateEmail
The name of the user given access to a Gmail account.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
A switch to run the cmdlet without prompting

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Domain
The target domain for this email settings cmdlet.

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
The target domain for this email settings cmdlet.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Email Settings API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Remove-GEmailSettingsDelegation)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

