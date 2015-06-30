#Remove-GAGroupMember

##Summary
Remove a member from a Google Apps group.

##Syntax
```powershell
Remove-GAGroupMember [-GroupName] <string> [[-Domain] <string>]
    [-UserName] <string> [[-Force]] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Remove-GAGroup allows for the removal of an existing Google Apps group member from a Google Apps group, on the server. This action should be considered permanent.

For more information, see the [Directory API Members Reference](https://developers.google.com/admin-sdk/directory/v1/reference/members).

##Parameters
####Unique Parameters
<None>

####Other Parameters
***Standard GroupMember Parameters*** - GroupName, UserName, Domain

***Are-you-sure Parameters*** - Force

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell
Remove-GAGroupMember -GroupName "group@domain.edu" -UserName "user.01@domain.edu" -Force
```

#####Description
Silence Remove user from group without a question.

#####Output

##See Also
[[Add-GAGroupMember|Add-GAGroupMember]] - Add members to a group.

[[Get-GAGroupMember|Get-GAGroupMember]] - Menbership of users