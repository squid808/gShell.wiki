#Set-GAChromeosdevice

##Summary
Updates a device's annotatedUser, annotatedLocation, or notes properties.

##Syntax
```powershell
Set-GAChromeosdevice [[-CustomerId] <string>] [[-Domain] <string>]
    [-DeviceId] <string> [[-AnnotatedLocation] <string>] [[-AnnotatedUser]
    <string>] [[-Notes] <string>] [[-OrgUnitPath] <string>] [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
Set-GAChromeosdevice allows you to update one or more settings for a given Chrome OS Device.

For more information, see the [Directory API Chromeosdevices Reference](https://developers.google.com/admin-sdk/directory/v1/reference/chromeosdevices).

##Parameters
####[API Parameters]()
#####*CustomerId*
The unique ID for the customer's Google account. As an account administrator, you can also leave this blank to use the my_customer alias to represent your account's customerId.

#####*DeviceId*
The unique ID of the device.

#####*AnnotatedLocation*
The address or location of the device as noted by the administrator. Maximum length is 200 characters. Empty values are allowed.

#####*AnnotatedUser*
The user of the device as noted by the administrator. Maximum length is 100 characters. Empty values are allowed.

#####*Notes*
Notes about this device added by the administrator. This property can be searched with the list method's query parameter. Maximum length is 500 characters. Empty values are allowed.

#####*OrgUnitPath*
The full parent path with the organization unit's name associated with the device. Path names are case insensitive. If the parent organization unit is the top-level organization, it is represented as a forward slash, /.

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
