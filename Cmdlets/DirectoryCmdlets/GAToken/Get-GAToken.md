#Get-GAToken

##Summary
Get information about one access token issued by a user, or the set of tokens specified user has issued to 3rd party applications.

##Syntax
```powershell
Get-GAToken [-UserKey] <string> [[-Domain] <string>] [-ClientId] <string>
    [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-GAToken [-UserKey] <string> [[-Domain] <string>] [[-All]] [-WhatIf]
    [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-GAToken allows you to retrieve one or all tokens a specified user has issued to 3rd party applications.

For more information, see the [Directory API Tokens Reference](https://developers.google.com/admin-sdk/directory/v1/reference/tokens).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/tokens/get)
#####*ClientId*
The Client ID of the application the token is issued to.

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
