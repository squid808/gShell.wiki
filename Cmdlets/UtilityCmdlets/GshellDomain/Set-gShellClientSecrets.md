#Set-gShellClientSecrets

##Summary
Add or update your Google Project's Client ID and Secret for gShell to use.

##Syntax
```powershell
Set-gShellClientSecrets [-ClientId] <string> [-ClientSecret] <string>
    [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
If you have set up your own project in the [Google Developers Console](https://console.developers.google.com/), you can go to the *APIs & auth* section and create a new Client ID of the **OAuth 2.0 Client ID** type, with subtype *Other* option. This provides you with a Client ID and Secret, which you can save for use in gShell.

This provides you with your own set of API quotas, rather than using the default pool that all other gShell users share.

##Parameters
#####*ClientId*
The ClientID provided in the project's *APIs & auth* section in the Google Console.

#####*ClientSecret*
The ClientSecret provided in the project's *APIs & auth* section in the Google Console.

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
[[Set-gShellClientSecrets]], [[Remove-gShellClientSecrets]]
