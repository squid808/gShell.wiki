#Get-GAAsp

##Summary
Get information about an ASP issued by a user or list the ASPs issued by a user.

##Syntax
```powershell
Get-GAAsp [-UserKey] <string> [[-Domain] <string>] [-CodeId] <int>
    [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-GAAsp [-UserKey] <string> [[-Domain] <string>] [-All] [-WhatIf]
    [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-GAAsp allows you to retrieve one or all application-specific passwords (ASPs) for a user. For more information, see the [Directory API'S Asps reference](https://developers.google.com/admin-sdk/directory/v1/reference/asps).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/asps/get)
#####*CodeID*
The unique ID of the ASP.

#####*UserKey*
Identifies the user in the API request. The value can be the user's primary email address, alias email address, or unique user ID.

####*Other Parameters*
***Standard Parameters*** - Domain

***Common Get All Parameters*** - All

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
