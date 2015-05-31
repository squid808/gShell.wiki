#Get-GAMobileDevice

##Summary
Retrieves a mobile device's properties or a list of all mobile devices for an account.

##Syntax
```powershell
Get-GAMobiledevice [[-CustomerId] <string>] [[-Domain] <string>]
    [-ResourceId] <string> [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-GAMobiledevice [[-CustomerId] <string>] [[-Domain] <string>] [[-All]]
    [[-MaxResults] <int>] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-GAMobileDevice allows you to get one or all mobile devices for an account.

For more information, see the [Directory API Mobiledevices Reference](https://developers.google.com/admin-sdk/directory/v1/reference/mobiledevices).

##Parameters
####API Parameters
#####*CustomerId*
The unique ID for the customer's Google account. As an account administrator, you can also leave this blank to use the my_customer alias to represent your account's customerId.

#####*ResourceId*
The unique ID the API service uses to identify the mobile device.

####*Other Parameters*
***Standard Parameters*** - Domain

***Common Get All Parameters*** - All, MaxResults

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell
PS C:\> $MobileDevices = Get-GAMobileDevice -All

PS C:\> $MobileDevices[0]

Applications                   :
BasebandVersion                :
BuildNumber                    :
DefaultLanguage                :
DeviceCompromisedStatus        : Undetected
DeviceId                       : Appl...Z
Email                          : {tedison@mydomain.com}
ETag                           : "Ab...yz"
FirstSyncRaw                   : 2010-01-01T10:00:00.000Z
FirstSync                      : 1/1/2010 10:00:00 AM
HardwareId                     :
Imei                           :
KernelVersion                  :
Kind                           : admin#directory#mobiledevice
LastSyncRaw                    : 1970-01-01T00:00:00.000Z
LastSync                       : 12/31/1969 7:00:00 PM
ManagedAccountIsOnOwnerProfile : False
Meid                           :
Model                          :
Name                           : {Tommy Edison}
NetworkOperator                :
Os                             :
ResourceId                     : AB..YZ
SerialNumber                   :
Status                         : UNKNOWN
Type                           : GOOGLE_SYNC
UserAgent                      :
WifiMacAddress                 :

...results clipped
```

#####Description
This example shows how to get all mobile devices in the default domain, to put it in a variable named MobileDevices and to access the first entry in that array.

#####Output
One or more objects of type Google.Apis.Admin.Directory.directory_v1.Data.MobileDevice

##See Also
