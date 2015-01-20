#Get-GAGroupmember

##Summary
Retrieve one or more members from one or all Google Apps groups.

##Syntax
```powershell
Get-GAGroupMember [-GroupName] <String> [[-UserName] <String>] [[-Members] [<SwitchParameter>]] [[-Managers] [<SwitchParameter>]] [[-Owners] [<SwitchParameter>]] [-MaxResults <Int32>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Get-GAGroupMember [-All] [<SwitchParameter>] [[-Cache] [<SwitchParameter>]] [[-ForceCacheReload] [<SwitchParameter>]] [[-Members] [<SwitchParameter>]] [[-Managers] [<SwitchParameter>]] [[-Owners] [<SwitchParameter>]] [-MaxResults <Int32>] [-MultiDomain [<SwitchParameter>]] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

##Detailed Description
Get-GAGroupMember allows you retrieve one Member from a Group, all Members for one Group, or all Members for all Groups in a Google Apps domain. It supports the gShell [[Caching|Caching]] and [[Max Results|Max-Results]] functionality.

If you retrieve one Member or all Members from one group, you will get a Member object. Multiple results will return a List<> of Member objects, and if you get all members in the domain (which will take a while) you will get a [[gShell Multi-Group Members List|GAMultiGroupMembersList]].

##Parameters
####Unique Parameters

#####*PARAM*

####Other Parameters

***Standard GroupMember Parameters*** - GroupName, UserName, Domain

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
