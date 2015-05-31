#New-GASchemaField

##Summary

##Syntax
```powershell
New-GASchemaField [-FieldName] <string> [-FieldType] <SchemaFieldType>
    {STRING | INT64 | BOOL | DOUBLE | EMAIL | PHONE | DATE} [[-Indexed]
    <bool>] [[-MultiValued] <bool>] [[-MinValue] <double>] [[-MaxValue]
    <double>] [[-ReadAccessType] <SchemaFieldReadAccessType> {ALL_DOMAIN_USERS
    | ADMINS_AND_SELF}] [-WhatIf] [-Confirm]  [<CommonParameters>]

New-GASchemaField [-SchemaFieldSpec] <SchemaFieldSpec> [-WhatIf]
    [-Confirm]  [<CommonParameters>]
```

##Detailed Description
New-GASchemaField allows you to create a single Schema Field easily (a gShell object). It does not make any changes to the Google servers, this is a step local to your machine only.

If you store this in a variable the fields can be updated afterwards.

If you use this Cmdlet to create a new Schema Field, you must also add it to a [[Schema Field Collection|New-GASchemaFieldCollection]] and send it to the server with [[Add-GASchema]] or [[Set-GASchema]].


##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/schemas/insert)
#####*FieldName*
The name of the field.

#####*FieldType*
The type of the field. Allowed types are: STRING, INT64, BOOL, DOUBLE, EMAIL, PHONE, DATE

#####*Indexed*
Boolean specifying whether the field is indexed or not. Default: true.

#####*MultiValued*
A boolean specifying whether this is a multi-valued field or not. Default: false.

#####*MinValue*
Maximum value of this field. This is meant to be indicative rather than enforced. Values outside this range will still be indexed, but search may not be as performant.

#####*MaxValue*
Minimum value of this field. This is meant to be indicative rather than enforced. Values outside this range will still be indexed, but search may not be as performant.

#####*ReadAccessType*
Specifies who can view values of this field. Valid values are: ALL_DOMAIN_USERS, ADMINS_AND_SELF


####*Other Parameters*
***Standard Parameters*** - Domain

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell
$FirstField = New-GASchemaField -FieldName FeeledNaym -FieldType EMAIL

$FirstField.FieldType = PHONE
```

#####Description
This creates a single new Schema Field and stores it in a variable. Then, the FieldType property is updated.

#####Output
None

##See Also
[[New-GASchemaFieldCollection]], [[Add-GASchema]], [[Set-GASchema]]
