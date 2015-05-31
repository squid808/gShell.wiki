#Get-GAOrgUnit

##Summary
Retrieves a single organization unit or a list of all organization units for an account.

##Syntax
```powershell
Get-GAOrgUnit [[-CustomerId] <string>] [[-Domain] <string>] [-OrgUnitPath]
    <string> [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-GAOrgUnit [[-Domain] <string>] [[-OrgUnitPath] <string>] [[-All]]
    [[-Type] <TypeEnum> {All | Children}] [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
Get-GAOrgUnit allows you to retrieve one or all organization units from your domain. There is a [[known issue|Known-Issues]] with getting the root OrgUnit.

For more information, see the [Directory API Orgunits Reference](https://developers.google.com/admin-sdk/directory/v1/reference/orgunits).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/orgunits/get)
#####*CustomerId*
The unique ID for the customer's Google account. As an account administrator, you can also leave this blank to use the my_customer alias to represent your account's customerId.

#####*OrgUnitPath*
The full path of the organization unit or its unique ID. Do not use a leading slash.

#####*Type*
Whether to return all sub-organizations or just immediate children. Acceptable values are: All, Children

####*Other Parameters*
***Standard Parameters*** - Domain

***Common Get All Parameters*** - All

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
