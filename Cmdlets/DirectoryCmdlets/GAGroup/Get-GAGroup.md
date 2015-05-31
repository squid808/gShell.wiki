#Get-GAGroup

##Summary
Retrieve one or more Google Apps groups.

##Syntax
```powershell
Get-GAGroup [[-Domain] <string>] [-UserName] <string> [-WhatIf] [-Confirm]
     [<CommonParameters>]

Get-GAGroup [-GroupName] <string> [[-Domain] <string>] [-WhatIf]
    [-Confirm]  [<CommonParameters>]

Get-GAGroup [[-Domain] <string>] [-All] [-MaxResults <int>] [-WhatIf]
    [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-GAGroup allows you retrieve one or all Groups in a Google Apps domain. It supports the gShell [[Max Results|Max-Results]] functionality.

You have the option to look for one group by name or to get all groups in the domain (up to the maximum, if specified). You can also look up all the groups for one particular user.

For more information, see the [Directory API Groups Reference](https://developers.google.com/admin-sdk/directory/v1/reference/groups).

##Parameters
####Unique Parameters
#####*UserName*
The user for whom you want to get all the groups. This will retrieve group memberships both in and outside of your domain.

####*Other Parameters*
***Standard Group Parameters*** - GroupName, Domain

***Common Get All Parameters*** - All, MaxResults



##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also

######Edited: 3/13/2015
