#Invoke-GAMobiledevice

##Summary
Takes an action that affects a mobile device. For example, remotely wiping a device.

##Syntax
```powershell
Invoke-GAMobiledevice [[-CustomerId] <string>] [[-Domain] <string>]
    [-ResourceId] <string> [-Action] <MobileDeviceAction> {admin_remote_wipe |
    admin_account_wipe | approve | block | cancel_remote_wipe_then_activate |
    cancel_remote_wipe_then_block} [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Invoke-GAMobiledevice allows you to take an action that affects a mobile device. See the Action parameter for a list of allowed actions.

For more information, see the [Directory API Mobiledevices Reference](https://developers.google.com/admin-sdk/directory/v1/reference/mobiledevices).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/mobiledevices/action)

#####*CustomerId*
The unique ID for the customer's Google account. As an account administrator, you can also leave this blank to use the my_customer alias to represent your account's customerId.

#####*ResourceId*
The unique ID the API service uses to identify the mobile device.

#####*Action*
The action to be performed on the device. Allowed values are:

  - *admin_remote_wipe*: If your user has Google Sync configured on a supported mobile device, an iOS device registered with the Google Mobile Management service, or an Android device with the Google Apps Device Policy app installed, you can remotely wipe the device. See the administration help center for more information.
  - *admin_account_wipe*: If your user has an Android device with the Google Apps Device Policy app installed, you can remotely wipe only Google Apps data from the device. See the administration help center for more information.
  - *approve*: Approves the device. If you've selected Enable device activation, devices that register after the device activation setting is enabled will need to be approved before they can start syncing with your domain. Enabling device activation forces the device user to install the Device Policy app to sync with Google Apps.
  - *block*: You can block a device at any time.
  - *cancel_remote_wipe_then_activate*: Specifies that a device's status is APPROVED, meaning activated, after a remote wipe action is cancelled.
  - *cancel_remote_wipe_then_block*: Specifies that a device's status is BLOCKED, meaning not activated, after a remote wipe action is cancelled.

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
