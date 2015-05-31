#Remove-GAToken

##Summary
Delete all access tokens issued by a user for an application.

##Syntax
```powershell
Remove-GAToken [-ClientId] <string> [[-Domain] <string>] [-UserKey]
    <string> [[-Force]] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Remove-GAToken allows you to delete all access tokens issued by a user for an application.

For more information, see the [Directory API Tokens Reference](https://developers.google.com/admin-sdk/directory/v1/reference/tokens).

##Parameters
####[API Parameters]()
#####*ClientId*
The Client ID of the application the token is issued to.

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
