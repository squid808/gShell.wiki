# Set-GAUser
## SYNOPSIS
update user.
This method supports patch semantics.

## SYNTAX

### NoPasswordProvided (Default)
```
Set-GAUser [-UserKey] <String> [-Domain <String>] [-WhatIf] [-Confirm]
```

### SecureString
```
Set-GAUser [-UserKey] <String> [[-NewGivenName] <String>] [[-NewFamilyName] <String>] [[-NewUserName] <String>]
 [[-Suspended] <Boolean>] [[-SecureStringPassword] <SecureString>] [[-ChangePasswordAtNextLogin] <Boolean>]
 [[-OrgUnitPath] <String>] [[-PropertyCollection] <GAUserPropertyCollection>] [-Domain <String>] [-WhatIf]
 [-Confirm]
```

### PasswordProvided
```
Set-GAUser [-UserKey] <String> [[-NewGivenName] <String>] [[-NewFamilyName] <String>] [[-NewUserName] <String>]
 [[-Suspended] <Boolean>] [[-NewPassword] <String>] [[-ChangePasswordAtNextLogin] <Boolean>]
 [[-OrgUnitPath] <String>] [[-PropertyCollection] <GAUserPropertyCollection>] [-Domain <String>] [-WhatIf]
 [-Confirm]
```

### PasswordGenerated
```
Set-GAUser [-UserKey] <String> [[-NewGivenName] <String>] [[-NewFamilyName] <String>] [[-NewUserName] <String>]
 [[-Suspended] <Boolean>] [[-PasswordLength] <Int32>] [-ShowNewPassword]
 [[-ChangePasswordAtNextLogin] <Boolean>] [[-OrgUnitPath] <String>]
 [[-PropertyCollection] <GAUserPropertyCollection>] [-Domain <String>] [-WhatIf] [-Confirm]
```

### Body
```
Set-GAUser [-UserKey] <String> [[-UserBody] <User>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
update user.
This method supports patch semantics.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GAUser -UserKey $SomeUserKeyString -UserBody $SomeUserObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserKey
User's name

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -NewGivenName
First Name

```yaml
Type: String
Parameter Sets: SecureString, PasswordProvided, PasswordGenerated
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -NewFamilyName
Last Name

```yaml
Type: String
Parameter Sets: SecureString, PasswordProvided, PasswordGenerated
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -NewUserName
Updated user's name

```yaml
Type: String
Parameter Sets: SecureString, PasswordProvided, PasswordGenerated
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Suspended
Indicates if user is suspended

```yaml
Type: Boolean
Parameter Sets: SecureString, PasswordProvided, PasswordGenerated
Aliases: 

Required: False
Position: 5
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -NewPassword
User's password

```yaml
Type: String
Parameter Sets: PasswordProvided
Aliases: 

Required: False
Position: 6
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -SecureStringPassword
A secure string password.

```yaml
Type: SecureString
Parameter Sets: SecureString
Aliases: 

Required: False
Position: 6
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -PasswordLength
Indicates the length of the password desired if it is to be automatically generated.

```yaml
Type: Int32
Parameter Sets: PasswordGenerated
Aliases: 

Required: False
Position: 7
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -ShowNewPassword
Indicates if the generated password should be shown

```yaml
Type: SwitchParameter
Parameter Sets: PasswordGenerated
Aliases: 

Required: False
Position: 8
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ChangePasswordAtNextLogin
Boolean indicating if the user should change password in next login

```yaml
Type: Boolean
Parameter Sets: SecureString, PasswordProvided, PasswordGenerated
Aliases: 

Required: False
Position: 9
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -OrgUnitPath
OrgUnit of User

```yaml
Type: String
Parameter Sets: SecureString, PasswordProvided, PasswordGenerated
Aliases: 

Required: False
Position: 10
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -PropertyCollection
A supplied property collection to update the user with.
Create with New/Get-GAUserPropertyCollection and update with New/Remove-GauserProperty

```yaml
Type: GAUserPropertyCollection
Parameter Sets: SecureString, PasswordProvided, PasswordGenerated
Aliases: 

Required: False
Position: 11
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserBody
JSON template for User object in Directory API.

```yaml
Type: User
Parameter Sets: Body
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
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
User's name

### Google.Apis.admin.Directory.directory_v1.Data.User
JSON template for User object in Directory API.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GAUser)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

