#New-GAUser

##Summary
Create a new Google Apps user.

##Syntax
```powershell
New-GAUser [-UserName] <String> [-GivenName] <String> [-FamilyName] <String> [[-PasswordLength] <Nullable`1[Int32]>] [[-ShowNewPassword] [<SwitchParameter>]] [[-IncludeInDirectory] <Nullable`1[Boolean]>] [[-Suspended] <Nullable`1[Boolean]>] [[-IpWhiteListed] <Nullable`1[Boolean]>] [[-ChangePasswordAtNextLogin] <Nullable`1[Boolean]>] [[-OrgUnitPath] <String>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
New-GAUser [-UserName] <String> [-GivenName] <String> [-FamilyName] <String> [[-Password] <String>] [[-IncludeInDirectory] <Nullable`1[Boolean]>] [[-Suspended] <Nullable`1[Boolean]>] [[-IpWhiteListed] <Nullable`1[Boolean]>] [[-ChangePasswordAtNextLogin] <Nullable`1[Boolean]>] [[-OrgUnitPath] <String>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

##Detailed Description
New-GAGroup allows you to create a new Google Apps user.

##Parameters
####Unique Parameters

#####*GivenName*
The user's first name. Required when creating a user account.

#####*FamilyName*
The user's last name. Required when creating a user account.

#####*PasswordLength*
If included, the script will generate a password of this length. The values are capped at a minimum value of 8 and a maximum value of 100. If no value is provided 8 characters will be used. Cannot be combined with the -Password property.

#####*ShowNewPassword*
If included, the generated password will be displayed in the console after the account is created. Cannot be combined with the -Password property.

#####*Password*
The password for the new account. Must be at least 8 characters and less than 100. Cannot be combined with -PasswordLength and -ShowNewPassword.

#####*IncludeInDirectory*
Specifies if the user should be included in the Google Apps directory.

#####*Suspended*
Indicates if the user is suspended.

#####*IpWhiteListed*
If true, the user's IP address is white listed.

#####*ChangePasswordAtNextLogin*
Indicates if the user is forced to change their password at next login.

#####*OrgUnitPath*
The full path of the parent organization associated with the user. If the parent organization is the top-level, it is represented as a forward slash (/).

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
