#Get-GAUserPhoto

##Summary
Retrieves the user's photo.

##Syntax
```powershell
Get-GAUserPhoto [-UserKey] <string> [[-Domain] <string>] [[-FilePath]
    <string>] [[-NoClobber]] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-GAUserPhoto allows you to retrieve a user's photo. If you don't specify a file path you will receive the raw data (if you want to store it in a variable or do other things with it). If you specify a file path, the file will be saved locally.

For more information, see the [Directory API User Photos Reference](https://developers.google.com/admin-sdk/directory/v1/reference/users/photos).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/users/photos/get)
#####*UserKey*
Identifies the user in the API request. The value can be the user's primary email address, alias email address, or unique user ID.

#####*FilePath*
The local path of the file you would like to save the picture as. The file extension will automatically be fixed if it conflicts.

####*Other Parameters*
***Standard Parameters*** - Domain

***Are-you-sure Parameters*** - NoClobber

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
