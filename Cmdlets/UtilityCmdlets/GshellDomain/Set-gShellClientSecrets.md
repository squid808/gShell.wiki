#Set-gShellClientSecrets

##Summary
Add or update your Google Project's Client ID and Secret for gShell to use.

##Syntax
```powershell
Set-gShellClientSecrets [-ClientId] <string> [-ClientSecret] <string>
    [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Before you can use gShell, you must create your own project in the [Google Developers Console](https://console.developers.google.com/) and get a Client ID and Secret. This allows you to tell Google which APIs you will be using with gShell, and allows them to keep track of your quotas. If you're unsure of how to proceed, please see a brief description below:

Step 1) [Create a new project](https://support.google.com/cloud/answer/6251787?hl=en). Name it something that makes sense to you, like 'gShell Toolkit for My Domain'.
Step 2) [Choose and enable which APIs you'd like to access](https://support.google.com/cloud/answer/6158841?authuser=0). If you don't enable an API here, gShell won't be able to access that API on your behalf.
Step 3) [Create new credentials](https://support.google.com/cloud/answer/6158849?hl=en&ref_topic=6262490&authuser=0). On step 6, choose 'Other' as the Application Type.

Following the above steps provides you with a Client ID and Secret, which you can save for use in gShell by using this Cmdlet.

##Parameters
#####*ClientId*
The ClientID provided in the project's *APIs & auth* section in the Google Console.

#####*ClientSecret*
The ClientSecret provided in the project's *APIs & auth* section in the Google Console.

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell
> Set-gShellClientSecrets -ClientId $ClientID -ClientSecret $ClientSecret
```

#####Description
Sets the Client ID and Secret, required before making any API calls.

#####Output

##See Also
[[Get-gShellClientSecrets]], [[Remove-gShellClientSecrets]]
