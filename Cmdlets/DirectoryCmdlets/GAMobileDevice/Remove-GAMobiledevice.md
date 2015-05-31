#Remove-GAMobiledevice

##Summary
Removes a mobile device.

##Syntax
```powershell
Remove-GAMobiledevice [[-CustomerId] <string>] [[-Domain] <string>]
    [-ResourceId] <string> [[-Force]] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Remove-GAMobiledevice allows you to remove a mobile device from the Google Apps domain.

For more information, see the [Directory API Mobiledevices Reference](https://developers.google.com/admin-sdk/directory/v1/reference/mobiledevices).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/mobiledevices/delete)
#####*CustomerId*
The unique ID for the customer's Google account. As an account administrator, you can also leave this blank to use the my_customer alias to represent your account's customerId.

#####*ResourceId*
The unique ID the API service uses to identify the mobile device.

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
