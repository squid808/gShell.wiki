#Remove-gShellUser

##Summary
Remove a user from a domain, about which gShell has saved authentication information.

##Syntax
```powershell
Remove-gShellUser [-UserEmail] <string> [[-Force]] [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
Remove-gShellUser allows you to remove a user from a saved domain. If you have more than one user in the domain, the remaining user is left. If you have no remaining users for that domain, the domain is also removed.

##Parameters
#####*UserEmail*
The email address of the user to remove from the saved file.

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
