#Get-GASchema

##Summary
Retrieve one or all schemas for a customer.

##Syntax
```powershell
Get-GASchema [-CustomerId] <string> [[-Domain] <string>] [-SchemaKey]
    <string> [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-GASchema [-CustomerId] <string> [[-Domain] <string>] [[-All]]
    [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-GASchema allows you to retrieve on or all schemas for a customer. You must provide the Customer ID which can be found in other queries.

For more information, see the [Directory API Schema Reference](https://developers.google.com/admin-sdk/directory/v1/reference/schemas).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/schemas/get)
#####*CustomerId*
Immutable ID of the Google Apps account.

#####*SchemaKey*
Name or immutable ID of the schema.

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
