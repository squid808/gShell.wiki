#Set-GAGroupMember

##Summary
Update the role of an existing Google Apps group member.

##Syntax
```powershell
Set-GAGroupMember [-GroupName] <String> [-UserName] <String> [-Role] <GroupMembershipRoles> [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Set-GAGroupMember [-MaxResults <Int32>] [-MultiDomain [<SwitchParameter>]] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

##Detailed Description
Set-GAGroupMember allows you to update the role of an existing Google Apps group member.

##Parameters
####Unique Parameters

#####*Role*
The member's role in a group. [Allowed values are: OWNER, MANAGER, MEMBER](https://support.google.com/a/answer/167094)

####Other Parameters
***Standard GroupMember Parameters*** - GroupName, UserName, Domain


##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
