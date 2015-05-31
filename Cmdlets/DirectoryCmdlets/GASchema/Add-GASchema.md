#Add-GASchema

##Summary
Create schema.

##Syntax
```powershell
Add-GASchema [-CustomerId] <string> [[-Domain] <string>]
    [-FieldCollection] <SchemaFieldCollection> [-WhatIf] [-Confirm]
    [<CommonParameters>]
```

##Detailed Description
Add-GASchema allows you to create a brand new Schema. You must provide a schema field collection, which is a custom gShell object.

For more information, see the [Directory API Schema Reference](https://developers.google.com/admin-sdk/directory/v1/reference/schemas).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/schemas/insert)
#####*CustomerId*
Immutable ID of the Google Apps account.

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
[[New-GASchemaField]], [[New-GASchemaFieldCollection]], [[Set-GASchema]]
