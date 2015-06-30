#Add-GAGroupMember

##Summary
Add a user to a Google Apps group as a member.

##Syntax
```powershell
Add-GAGroupMember [-GroupName] <string> [[-Domain] <string>] [-UserName]
    <string> [[-Role] <GroupMembershipRoles> {MEMBER | MANAGER | OWNER}]
    [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Add an existing Google Apps User to a Group as a Member. Currently you can only add members from the same domain to a group, remind me to look in to that.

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
[[Get-GAGroupMember|Get-GAGroupMember]] - Menbership of users

[[Remove-GAGroupMember|Remove-GAGroupMember]] - Remove Menbership from users
