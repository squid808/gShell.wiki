#Get-GAUserAlias

##Summary
Retrieve one or more Google Apps aliases.

##Syntax
```powershell
Get-GAUserAlias [-UserName] <string> [[-Domain] <string>] [-WhatIf]
    [-Confirm]  [<CommonParameters>]

Get-GAUserAlias [[-Domain] <string>] [[-All]] [[-Cache]]
    [[-ForceCacheReload]] [[-ReturnGoogleAPIObjects]] [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
Get-GAUserAlias allows you retrieve one or all UserAliases in a Google Apps domain. It supports the gShell [[Max Results|Max-Results]] functionality.

You have the option to look for all of one user's aliases by name or to get all user aliases in the domain (up to the maximum, if specified).

For more information, see the [Directory API Users.aliases Reference](https://developers.google.com/admin-sdk/directory/v1/reference/users/aliases).

##Parameters
####Unique Parameters
<None>

####Other Parameters

***Standard User Parameters*** - UserName, Domain

***Common Get All Parameters*** - All, MaxResults

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also

######Edited: 3/13/2015
