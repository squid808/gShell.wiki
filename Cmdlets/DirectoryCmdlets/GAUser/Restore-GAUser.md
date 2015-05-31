#Restore-GAUser

##Summary
Restore a deleted Google Apps user, if applicable.

##Syntax
```powershell
Restore-GAUser [-UserID] <string> [[-Domain] <string>] [[-OrgUnitPath]
    <string>] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Restore-GAUser allows you to [restore a recently deleted user](https://support.google.com/a/answer/1397578?hl=en). Please see the [Google documentation](https://support.google.com/a/answer/1397578?hl=en) on the restrictions for restoring users.

For more information, see the [Directory API Users Reference](https://developers.google.com/admin-sdk/directory/v1/reference/users).

##Parameters
####Unique Parameters

#####*UserID*
Identifies the user in the API request. The value must be the user's unique user ID.

#####*OrgUnitPath*
The destination OrgUnit of the User.

####Other Parameters

***Standard User Parameters*** - Domain

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
