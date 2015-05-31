#Set-GAGroupMember

##Summary
Update the role of an existing Google Apps group member.

##Syntax
```powershell
Set-GAGroupMember [-GroupName] <string> [[-Domain] <string>] [-UserName]
    <string> [-Role] <GroupMembershipRoles> {MEMBER | MANAGER | OWNER}
    [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Set-GAGroupMember allows you to update the role of an existing Google Apps group member.

For more information, see the [Directory API Members Reference](https://developers.google.com/admin-sdk/directory/v1/reference/members).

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
