#Get-GshellUser

##Summary
Retrieve a list of all users, the individual information for one user, the overall default user or the default user for a specific domain.


##Syntax
```powershell
Get-gShellUser [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-gShellUser [[-UserEmail] <string>] [-WhatIf] [-Confirm]  
    [<CommonParameters>]

Get-gShellUser [[-Default]] [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-gShellUser [[-Default]] [[-Domain] <string>] [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
Get-gShellUser allows you to gather information on the users gShell has saved, in terms of who has been authenticated and with what information and scopes. This is useful to check which default users are associated with which domains, or which user is the default overall. If you want just a list of the users, you can easily get that too.

##Parameters
#####*UserEmail*
The email address of an authenticated user for whom you'd like to retrieve the saved information. If you're not sure who is saved, run the Cmdlet with no parameters first to get a list of all users.

#####*Default*
Indicates that you want the default user for the given domain. If you don't specify a domain, it will return the default user overall.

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
[[Set-gShellUser]], [[Remove-gShellUser]]
