#Remove-GAUserProperty

##Summary
Remove one or more properties from a Google Apps user.

#WARNING:
<font color="red">***At the time of release of this version there is a bug in the Google API preventing the deletion of User Properties. For more information, see https://code.google.com/a/google.com/p/apps-api-issues/issues/detail?id=3701 - if you would like this fixed please star the issue to bring it more to their attention. There is no guarantee your information will be deleted.***</font>

##Syntax
```powershell
Remove-GAUserProperty [-GShellObject <GShellUserObject>] [[-PropertyType] <GAUserPropertyType>] [[-ClearType] [<SwitchParameter>]] [[-Force] [<SwitchParameter>]] [[-UserName] <String>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Remove-GAUserProperty [-GShellObject <GShellUserObject>] [[-PropertyType] <GAUserPropertyType>] [[-Index] <Int32>] [[-Force] [<SwitchParameter>]] [[-UserName] <String>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Remove-GAUserProperty [-GShellObject <GShellUserObject>] [[-ClearAll] [<SwitchParameter>]] [[-Force] [<SwitchParameter>]] [[-UserName] <String>] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

```powershell
Remove-GAUserProperty [-GShellObject <GShellUserObject>] [[-Force] [<SwitchParameter>]] [[-UserName] <String>] [-MaxResults <Int32>] [-MultiDomain [<SwitchParameter>]] [[-Domain] <String>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [<CommonParameters>]
```

##Detailed Description
Remove-GAUserProperty allows for the removal of one extended user property by index, all the properties of one type, or all properties of all types. See [[Working-With-User-Properties|Working-With-User-Properties]] for more information.

##Parameters
####Unique Parameters

#####*GShellObject*
Since the results of Get-GAUser include the [[UserProperty|GAUserProperty]] information already (albeit not in a pretty way), you can pass a [[GShellUserObject|GAUser]] instead of pulling one down from the server.

#####*PropertyType*
The extended property type to remove one or all properties from. Possible options are: address, email, externalid, im, organization, phone, and relation

#####*Index*
The index number of the property that needs to be removed. This value is 0-indexed, and therefore counting starts at 0 instead of 1. So, for a property with three entries in it, the indexes would be 0, 1 and 2. Cannot be used with -ClearType or -ClearAll.

#####*ClearType*
Indicates that all information should be cleared for the given property type. Cannot be used with -Index or -ClearAll.

#####*ClearAll*
Indicates that all information should be cleared for all property types. Cannot be used with -Index, -ClearType or -PropertyType.

#####*PARAM*

####Other Parameters

***Standard User Parameters*** - UserName, Domain

***Are-you-sure Parameters*** - Force

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
