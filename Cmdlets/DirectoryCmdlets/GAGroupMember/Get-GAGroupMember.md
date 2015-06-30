#Get-GAGroupmember

##Summary
Retrieve one or more members from one or all Google Apps groups.

##Syntax
```powershell
Get-GAGroupMember [-GroupName] <string> [[-Domain] <string>] [[-UserName]
    <string>] [[-Members]] [[-Managers]] [[-Owners]] [-WhatIf] [-Confirm]  
    [<CommonParameters>]

Get-GAGroupMember [[-Domain] <string>] [-All] [[-Members]] [[-Managers]]
    [[-Owners]] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-GAGroupMember allows you retrieve one Member from a Group, all Members for one Group, or all Members for all Groups in a Google Apps domain. It supports the gShell [[Max Results|Max-Results]] functionality.

If you retrieve one Member or all Members from one group, you will get a Member object. Multiple results will return a List<> of Member objects, and if you get all members in the domain (which will take a while) you will get a [[gShell Multi-Group Members List|GAMultiGroupMembersList]].

For more information, see the [Directory API Members Reference](https://developers.google.com/admin-sdk/directory/v1/reference/members).

##Parameters
####Unique Parameters

#####*PARAM*

####Other Parameters

***Standard GroupMember Parameters*** - GroupName, UserName, Domain

***Common Get All Parameters*** - All, MaxResults

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS> 
```powershell
Get-GAGroupMember -GroupName "groupmail@domain.edu"
```

#####Description
Get all users from a specific group.

#####Output

```powershell
Email : uesr.01@domain.edu
ETag  : "xxxASDFxxx"
Id    : 100000000000000000001
Kind  : admin#directory#member
Role  : MEMBER
Type  : USER

Email : user.02@domain.edu
ETag  : "xxxASDFxxx"
Id    : 100000000000000000002
Kind  : admin#directory#member
Role  : MEMBER
Type  : USER
```

##See Also
[[Add-GAGroupMember|Add-GAGroupMember]] - Add members to a group.

[[Remove-GAGroupMember|Remove-GAGroupMember]] - Remove Menbership from users

######Edited: 3/13/2015