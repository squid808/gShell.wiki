#Get-GAUser

##Summary
Retrieve one or more Google Apps users.

##Syntax
```powershell
Get-GAUser [-UserName] <String> [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Get-GAUser [[-All] [<SwitchParameter>]] [-MaxResults <Int32>] [-MultiDomain [<SwitchParameter>]] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

##Detailed Description
Get-GAUser allows you retrieve one or all Users in a Google Apps domain. It supports the gShell [[Max Results|Max-Results]] functionality.

You have the option to look for one user by name or to get all users in the domain (up to the maximum, if specified).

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
