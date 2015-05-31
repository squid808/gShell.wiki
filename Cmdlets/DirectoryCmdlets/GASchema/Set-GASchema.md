#Set-GASchema

##Summary
Update schema.

##Syntax
```powershell
Set-GASchema [-CustomerId] <string> [[-Domain] <string>] [-SchemaKey]
    <string> [-FieldCollection] <SchemaFieldCollection> [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
Set-GASchema allows you to update a schema. You must provide a schema field collection, which will replace any provided values. It is recommended to retrieve the schema, make changes, and push the full schema (even existing values) back to the server with a get-update-set flow.

For more information, see the [Directory API Schema Reference](https://developers.google.com/admin-sdk/directory/v1/reference/schemas).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/schemas/patch)
#####*CustomerId*
Immutable ID of the Google Apps account.

#####*SchemaKey*
Name or immutable ID of the schema.

#####*SchemaFieldCollection*
A gShell object representing a collection of one or more schema fields.

####*Other Parameters*
***Standard Parameters*** - Domain

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
[[New-GASchemaField]], [[New-GASchemaFieldCollection]], [[Add-GASchema]]
