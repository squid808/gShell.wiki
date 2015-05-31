#Remove-GAAsp

##Summary
Delete an ASP issued by a user.

##Syntax
```powershell
Remove-GAAsp [-UserKey] <string> [[-Domain] <string>] [[-Force]]
    [-WhatIf] [-Confirm] [<CommonParameters>]
```

##Detailed Description
Remove-GAAsp allows you to remove a single application-specific password (ASP) for a user. For more information, see the [Directory API'S Asps reference](https://developers.google.com/admin-sdk/directory/v1/reference/asps).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/asps/get)
#####*CodeID*
The unique ID of the ASP.

#####*UserKey*
Identifies the user in the API request. The value can be the user's primary email address, alias email address, or unique user ID.

####*Other Parameters*
***Standard Parameters*** - Domain

***Are-you-sure Parameters*** - Force

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
