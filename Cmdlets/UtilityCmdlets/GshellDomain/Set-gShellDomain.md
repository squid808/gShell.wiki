#Set-gShellDomain

##Summary
Add or update a Domain for which gShell will save the authentication information.

##Syntax
```powershell
Set-gShellDomain [-Domain] <string> [[-SetAsDefault]] [[-DefaultUser]
    <string>] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Set-gShellDomain allows you to add or update a domain in the saved file. If you add something that hasn't been authenticated yet, you'll be prompted to do so the next time you use it for a cmdlet. Or, you can use [[Invoke-ScopeManager]].

##Parameters
#####*SetAsDefault*
Update the saved file to use this domain as the default domain.

#####*DefaultUser*
If provided, this user will be set as this domain's default user.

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
[[Get-gShellDomain]], [[Remove-gShellDomain]]
