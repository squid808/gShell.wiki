#Remove-GAOrgUnit

##Summary
Removes an organization unit.

##Syntax
```powershell
Remove-GAOrgUnit [[-CustomerId] <string>] [[-Domain] <string>]
    [-OrgUnitPath] <string> [[-Force]] [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
Remove-GAOrgUnit allows you to delete an OrgUnit from your domain.

For more information, see the [Directory API Orgunits Reference](https://developers.google.com/admin-sdk/directory/v1/reference/orgunits).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/orgunits/delete)
#####*CustomerId*
The unique ID for the customer's Google account. As an account administrator, you can also leave this blank to use the my_customer alias to represent your account's customerId.

#####*OrgUnitPath*
The full path of the organization unit or its unique ID. Do not provide a leading slash.

####*Other Parameters*
***Standard Parameters*** - Domain

***Are-you-sure Parameters*** - Force

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell
PS H:\> Remove-GAOrgUnit -OrgUnitPath "OrgUnitWithoutSlash/ThisOneGetsDeleted"
```

#####Description


#####Output

##See Also
