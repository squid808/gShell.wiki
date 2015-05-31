#Set-GAUserPhoto

##Summary
Add or update a photo for a user.

##Syntax
```powershell
Set-GAUserPhoto [-UserKey] <string> [[-Domain] <string>] [-Path] <string>
    [[-Height] <int>] [[-MimeType] <MimeTypeEnum> {JPEG | PNG | GIF | BMP |
    TIFF}] [[-Width] <int>] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Set-GAUserPhoto allows you to update a user's photo, or add one if it doesn't already exist.

For more information, see the [Directory API User Photos Reference](https://developers.google.com/admin-sdk/directory/v1/reference/users/photos).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/users/photos/update)
#####*UserKey*
Identifies the user in the API request. The value can be the user's primary email address, alias email address, or unique user ID.

#####*Path*
The full path to the image file you wish to upload.

#####*Height*
Height of the photo in pixels.

#####*MimeType*
The MIME type of the photo. Allowed values are JPEG, PNG, GIF, BMP, TIFF.

#####*Width*
Width of the photo in pixels.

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
