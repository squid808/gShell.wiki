#Get-GAUserProperty

##Summary
Retrieve one or all extra properties for a Google Apps user.

##Syntax
```powershell
Get-GAUserProperty [[-UserName] <string>] [[-Domain] <string>]
    [[-GShellObject] <GShellUserObject>] [-PropertyType] <GAUserPropertyType>
    {address | email | externalid | im | organization | phone | relation}
    [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-GAUserProperty [[-UserName] <string>] [[-Domain] <string>]
    [[-GShellObject] <GShellUserObject>] [-AllTypes] [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
Get-GAUserProperty allows you retrieve all extended properties of one type for a user or all extended properties of all types for a user. See [[Working-With-User-Properties|Working-With-User-Properties]] for more information.

##Parameters
####Unique Parameters

#####*PropertyType*
The extended property type to retrieve. Possible options are: address, email, externalid, im, organization, phone, and relation

#####*AllTypes*
Indicates that all property types should be retrieved.

#####*GShellObject*
Since the results of Get-GAUser include the [[UserProperty|GAUserProperty]] information already (albeit not in a pretty way), you can pass a [[GShellUserObject|GAUser]] instead of pulling one down from the server.

####Other Parameters

***Standard User Parameters*** - UserName, Domain

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
