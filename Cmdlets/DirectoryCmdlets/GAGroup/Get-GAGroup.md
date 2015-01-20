#Get-GAGroup

##Summary
Retrieve one or more Google Apps groups.

##Syntax
```powershell
Get-GAGroup [-MaxResults <Int32>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Get-GAGroup [-GroupName] <String> [-MaxResults <Int32>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Get-GAGroup [-All] [<SwitchParameter>] [[-Cache] [<SwitchParameter>]] [[-ForceCacheReload] [<SwitchParameter>]] [-MaxResults <Int32>] [-MultiDomain [<SwitchParameter>]] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

##Detailed Description
Get-GAGroup allows you retrieve one or all Groups in a Google Apps domain. It supports the gShell [[Caching|Caching]] and [[Max Results|Max-Results]] functionality.

You have the option to look for one group by name or to get all groups in the domain (up to the maximum, if specified).

##Parameters
####Unique Parameters
None

####*Other Parameters*
***Standard Group Parameters*** - GroupName, Domain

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

######Edited: 1/19/2015
