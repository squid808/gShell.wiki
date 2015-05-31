#New-GASchemaFieldCollection

##Summary

##Syntax
```powershell
New-GASchemaFieldCollection [-SchemaName] <string> [[-Field]
    <SchemaField>] [-WhatIf] [-Confirm]  [<CommonParameters>]

New-GASchemaFieldCollection [[-Schema] <Schema>] [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
New-GASchemaFieldCollection allows you to create a Schema Field Collection (a gShell object). Once you have [[created at least one Schema Field|New-GASchemaField]] you will need to add it to a Schema Field Collection in order for Google to accept it.

Since this is a collection, you have the ability to call on various helper methods:

- Add() - add a single schema field to this collection
- AddRange() - add a collection of schema fields to this collection
- Clear() - clear the list of all schema fields
- GetFields() - return a list of all schema fields
- RemoveAt() - provide an index number and remove the schema field at that index

You can also add schema fields or other collections to a collection using the += operator: ```$Collection1 += $SchemaField```

##Parameters
####API Parameters
#####*SchemaName*
The schema's name.

#####*Field*
An optional parameter to create the Collection starting with a single Field.

####*Other Parameters*
***Standard Parameters*** - Domain

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell
$Coll1 = New-GASchemaFieldCollection -SchemaName MyNewSchema

$Coll1.Add($TestSchemaField1)

$Coll1 += $TestSchemaField2
```

#####Description
This will create a new Schema Field Collection, store it in a variable and add two Schema Fields in different manners.

#####Output

##See Also
[[New-GASchemaField]], [[Add-GASchema]], [[Set-GASchema]]
