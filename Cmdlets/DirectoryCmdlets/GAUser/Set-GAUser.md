#Set-GAUser

##Summary
Update an existing Google Apps user.

##Syntax
```powershell
Set-GAUser [-UserName] <String> [[-NewGivenName] <String>] [[-NewFamilyName] <String>] [[-NewUserName] <String>] [[-Suspended] <Nullable`1[Boolean]>] [[-ChangePasswordAtNextLogin] <Nullable`1[Boolean]>] [-PropertyCollection <GAUserPropertyCollection>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Set-GAUser [-UserName] <String> [[-NewGivenName] <String>] [[-NewFamilyName] <String>] [[-NewUserName] <String>] [[-Suspended] <Nullable`1[Boolean]>] [[-NewPassword] <String>] [[-ChangePasswordAtNextLogin] <Nullable`1[Boolean]>] [-PropertyCollection <GAUserPropertyCollection>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Set-GAUser [-UserName] <String> [[-NewGivenName] <String>] [[-NewFamilyName] <String>] [[-NewUserName] <String>] [[-Suspended] <Nullable`1[Boolean]>] [[-PasswordLength] <Nullable`1[Int32]>] [[-ShowNewPassword] [<SwitchParameter>]] [[-ChangePasswordAtNextLogin] <Nullable`1[Boolean]>] [-PropertyCollection <GAUserPropertyCollection>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

##Detailed Description
Set-GAUser allows you to update one or more settings of an existing Google Apps User. The UserName is the existing UserName of the address (the bit before @domain.com). This is required to identify the user that needs to be changed.

This Cmdlet can be used in conjunction with the products of [[Get-GAUserProperty|Get-GAUserProperty]], [[New-GAUserProperty|New-GAUserProperty]] and [[New-GAUerPropertyCollection|New-GAUerPropertyCollection]]. See [[Working-With-User-Properties|Working-With-User-Properties]] for more information.

##Parameters
####Unique Parameters

#####*NewGivenName*
The user's new first name.

#####*NewFamilyName*
The user's new last name.

#####*NewUserName*
The user's primary email address (the bit before @domain.com).  The primaryEmail must be unique and cannot be an alias of another user.

#####*Suspended*
Indicates if the user is suspended.

#####*PasswordLength*
If included, the script will generate a password of this length. The values are capped at a minimum value of 8 and a maximum value of 100. If no value is provided 8 characters will be used. Cannot be combined with the -NewPassword property.

#####*ShowNewPassword*
If included, the generated password will be displayed in the console after the account is created. Cannot be combined with the -NewPassword property.

#####*NewPassword*
The new password for the account. Must be at least 8 characters and less than 100. Cannot be combined with -PasswordLength and -ShowNewPassword.

#####*ChangePasswordAtNextLogin*
Indicates if the user is forced to change their password at next login.

#####*PropertyCollection*
If included sets all extended properties to the values found in the attached PropertyCollection. If a value is empty, it is ignored but not removed. To remove Properties from a user, see [[Remove-GAUserProperty|Remove-GAUserProperty]].

####Other Parameters

***Standard User Parameters*** - UserName, Domain

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
