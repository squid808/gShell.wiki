#Get-GAChromeosdevice

##Summary
Retrieves a single Chrome OS device's properties or a list of Chrome OS devices within an account.

##Syntax
```powershell
Get-GAChromeosdevice [[-CustomerId] <string>] [[-Domain] <string>]
    [-DeviceId] <string> [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-GAChromeosdevice [[-CustomerId] <string>] [[-Domain] <string>] [[-All]]
    [[-MaxResults] <int>] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-GAChromeosdevice allows you to retrieve one or all Chrome OS devices within an account. It supports the gShell [[Max Results|Max-Results]] functionality.

For more information, see the [Directory API Chromeosdevices Reference](https://developers.google.com/admin-sdk/directory/v1/reference/chromeosdevices).

##Parameters
####[API Parameters]()
#####*CustomerId*
The unique ID for the customer's Google account. As an account administrator, you can also leave this blank to use the my_customer alias to represent your account's customerId.

#####*DeviceId*
The unique ID of the device.


####*Other Parameters*
***Standard Parameters*** - Domain

***Common Get All Parameters*** - All, MaxResults

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
