#Get-gShellDomain

##Summary
Retrieve the default domain, a specific domain, or all domains that are saved and authenticated by gShell.

##Syntax
```powershell
Get-gShellDomain [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-gShellDomain [[-Domain] <string>] [-WhatIf] [-Confirm]  
    [<CommonParameters>]

Get-gShellDomain [[-Default]] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-gShellDomain revolves around custom gShell objects that represent the saved authentication information that gShell has saved for you within the fancy encrypted file.

You can retrieve all domains by supplying no parameters, the default domain or a specific domain.

##Parameters
#####*Default*
If supplied, only returns the default domain. This is the domain that gShell will use when you choose to omit the domain, for instance with ```Get-GAUser MyUser```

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
[[Set-gShellDomain]], [[Remove-gShellDomain]]
