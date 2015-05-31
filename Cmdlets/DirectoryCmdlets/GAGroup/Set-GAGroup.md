#Set-GAGroup

##Summary
Update the settings of an existing Google Apps group.

##Syntax
```powershell
Set-GAGroup [-GroupName] <string> [[-Domain] <string>] [[-NewDescription]
    <string>] [[-NewName] <string>] [[-NewEmailAddress] <string>] [-WhatIf]
    [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Set-GAGroup allows you to update one or more settings of an existing Google Apps Group. The GroupName is the existing GroupName of the address (the bit before @domain.com). This is required to identify the group that needs to be changed.

For more information, see the [Directory API Groups Reference](https://developers.google.com/admin-sdk/directory/v1/reference/groups).

##Parameters
####Unique Parameters

#####*NewDescription*
A new extended description to help users determine the purpose of a group. For example, you can include information about who should join the group, the types of messages to send to the group, links to FAQs about the group, or related groups. Maximum length is 4,096 characters.

#####*NewName*
The group's new formatted name. For a name's character usage rules, see the [administration help center](https://support.google.com/a/answer/33386).

#####*NewEmailAddress*
The group's new email address (the part before the @domain.com). If your account has multiple domains, specify the appropriate domain for the email address. The email must be unique.

####Other Parameters

***Standard Group Parameters*** - GroupName, Domain

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
