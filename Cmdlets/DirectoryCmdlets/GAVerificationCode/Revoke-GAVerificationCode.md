#Revoke-GAVerificationCode

##Summary
Invalidate the current backup verification codes for the user.

##Syntax
```powershell
Revoke-GAVerificationCode [-UserKey] <string> [[-Domain] <string>]
    [[-Force]] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Revoke-GAVerificationCode allows you to invalidate the current verification codes for the user.

For more information, see the [Directory API VerificationCodes Reference](https://developers.google.com/admin-sdk/directory/v1/reference/verificationCodes).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/verificationCodes/invalidate)
#####*UserKey*
Identifies the user in the API request. The value can be the user's primary email address, alias email address, or unique user ID. 

####*Other Parameters*
***Standard Parameters*** - Domain

***Are-you-sure Parameters*** - Force

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
