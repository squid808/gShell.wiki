#New-GAOrgUnit

##Summary
Adds an organization unit.

##Syntax
```powershell
New-GAOrgUnit [[-CustomerId] <string>] [[-Domain] <string>] [-Name]
    <string> [[-ParentOrgUnitPath] <string>] [[-BlockInheritance] <bool>]
    [[-Description] <string>] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
New-GAOrgUnit allows you to create a new OrgUnit within your organization.

For more information, see the [Directory API Orgunits Reference](https://developers.google.com/admin-sdk/directory/v1/reference/orgunits).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/orgunits/insert)
#####*CustomerId*
The unique ID for the customer's Google account. As an account administrator, you can also leave this blank to use the my_customer alias to represent your account's customerId.

#####*Name*
The organization unit's path name. For example, an organization unit's name within the /corp/support/sales_support parent path is sales_support.

#####*ParentOrgUnitPath*
The full path of the parent organization unit or its unique ID. Use "/" for the root. Requires a leading slash.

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
New-GAOrgUnit -ParentOrgUnitPath "/OrgUnitWithSlash" -Name "MyOrgUnitToCreate"
```

#####Description


#####Output

##See Also
