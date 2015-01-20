#Get-GAUserAlias

##Summary
Retrieve one or more Google Apps aliases.

##Syntax
```powershell
Get-GAUserAlias [-UserName] <String> [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Get-GAUserAlias [[-All] [<SwitchParameter>]] [[-Cache] [<SwitchParameter>]] [[-ForceCacheReload] [<SwitchParameter>]] [[-ReturnGoogleAPIObjects] [<SwitchParameter>]] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Get-GAUserAlias [-MaxResults <Int32>] [-MultiDomain [<SwitchParameter>]] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

##Detailed Description
Get-GAUserAlias allows you retrieve one or all UserAliases in a Google Apps domain. It supports the gShell [[Caching|Caching]] and [[Max Results|Max-Results]] functionality.

You have the option to look for all of one user's aliases by name or to get all user aliases in the domain (up to the maximum, if specified).

##Parameters
####Unique Parameters
<None>

####Other Parameters

***Standard User Parameters*** - UserName, Domain

***Common Get All Parameters*** - All, MaxResults

***Cache Parameters*** - Cache, ForceCacheReload

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
