#Get-gShellClientSecrets

##Summary
Retrieve saved Client Secrets, if any.

##Syntax
```powershell
Get-gShellClientSecrets [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
If you have set up your own project in the [Google Developers Console](https://console.developers.google.com/), you can go to the *APIs & auth* section and create a new Client ID of the **Client ID for native application** type. This provides you with a Client ID and Secret, which you can save for use in gShell.

This provides you with your own set of API quotas, rather than using the default pool that all other gShell users share.

Get-gShellClientSecrets returns the information you have saved, if any. If you have none stored, you'll get an error.

##Parameters
<None>

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
[[Set-gShellClientSecrets]], [[Remove-gShellClientSecrets]]
