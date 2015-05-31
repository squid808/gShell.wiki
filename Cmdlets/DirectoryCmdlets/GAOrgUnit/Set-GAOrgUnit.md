#Set-GAOrgUnit

##Summary
Updates an organization unit.

##Syntax
```powershell
Set-GAOrgUnit [[-CustomerId] <string>] [[-Domain] <string>] [-OrgUnitPath]
    <string> [[-Name] <string>] [[-ParentOrgUnitPath] <string>]
    [[-BlockInheritance] <bool>] [[-Description] <string>] [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
Set-GAOrgUnit allows you to update one or more fields on an existing OrgUnit.

For more information, see the [Directory API Orgunits Reference](https://developers.google.com/admin-sdk/directory/v1/reference/orgunits).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/orgunits/patch)
#####*CustomerId*
The unique ID for the customer's Google account. As an account administrator, you can also leave this blank to use the my_customer alias to represent your account's customerId.

#####*OrgUnitPath*
The current, full path of the organization unit or its unique ID. Do not use a leading slash.

#####*Name*
The organization unit's new path name.

#####*BlockInheritance*
Determines if a sub-organization unit can inherit the settings of the parent organization. The default value is false, meaning a sub-organization unit inherits the settings of the nearest parent organization unit.

#####*Description*
Description of the organization unit.

####*Other Parameters*
***Standard Parameters*** - Domain

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell
PS C:\> Set-GAOrgUnit -OrgUnitPath "ParentOUName/Boring" -Name "SomethingFun"
 -Description "I changed the name to SomethingFun"
```

#####Description


#####Output

##See Also
