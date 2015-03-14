#Set-GAUser

##Summary
Update an existing Google Apps user.

##Syntax
```powershell
Set-GAUser [-UserName] <String> [[-NewGivenName] <String>] [[-NewFamilyName] <String>] [[-NewUserName] <String>] [[-Suspended] <Nullable`1[Boolean]>] [[-ChangePasswordAtNextLogin] <Nullable`1[Boolean]>] [[-OrgUnitPath] <String>] [-PropertyCollection <GAUserPropertyCollection>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Set-GAUser [-UserName] <String> [[-NewGivenName] <String>] [[-NewFamilyName] <String>] [[-NewUserName] <String>] [[-Suspended] <Nullable`1[Boolean]>] [[-NewPassword] <String>] [[-ChangePasswordAtNextLogin] <Nullable`1[Boolean]>] [[-OrgUnitPath] <String>] [-PropertyCollection <GAUserPropertyCollection>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Set-GAUser [-UserName] <String> [[-NewGivenName] <String>] [[-NewFamilyName] <String>] [[-NewUserName] <String>] [[-Suspended] <Nullable`1[Boolean]>] [[-PasswordLength] <Nullable`1[Int32]>] [[-ShowNewPassword] [<SwitchParameter>]] [[-ChangePasswordAtNextLogin] <Nullable`1[Boolean]>] [[-OrgUnitPath] <String>] [-PropertyCollection <GAUserPropertyCollection>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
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

#####*OrgUnitPath*
The full path of the parent organization associated with the user. If the parent organization is the top-level, it is represented as a forward slash (/).

#####*PropertyCollection*
If included sets all extended properties to the values found in the attached PropertyCollection. If a property value in the collection is empty, it is ignored and not removed. To remove Properties from a user, see [[Remove-GAUserProperty|Remove-GAUserProperty]].

<font color="red">Important! When you are working with multiple properties of the same type, you MUST keep all of those properties in the PropertyCollection you are working with and pass them all back to Google, even if you didn't update all of them. For instance, if you have three Im objects and want to update one of them, you must retrieve all three in to a PropertyCollection, make your desired change, and then supply all three in a property collection. Otherwise, only the included Im object(s) would be saved to the User and the others would be lost!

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

######Edited: 3/13/2015
