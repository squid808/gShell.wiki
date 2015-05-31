#New-GAGroup

##Summary
Create a new Google Apps group.

##Syntax
```powershell
New-GAGroup [-GroupName] <string> [[-Domain] <string>] [[-FormattedName]
    <string>] [[-Description] <string>] [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
New-GAGroup allows you to create a new Google Apps group. For more information, see the [Directory API Groups Reference](https://developers.google.com/admin-sdk/directory/v1/reference/groups).

##Parameters
####Unique Parameters

#####*FormattedName*
The group's formatted name. For a name's character usage rules, see the [administration help center](https://support.google.com/a/answer/33386).

#####*Description*
An extended description to help users determine the purpose of a group. For example, you can include information about who should join the group, the types of messages to send to the group, links to FAQs about the group, or related groups. Maximum length is 4,096 characters.

####Other Parameters
**Standard Group Parameters** - GroupName, Domain

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
