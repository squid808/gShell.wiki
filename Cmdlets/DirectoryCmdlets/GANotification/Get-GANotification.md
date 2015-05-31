#Get-GANotification

##Summary
Retrieves a notification or a list of notifications.

##Syntax
```powershell
Get-GANotification [-Customer] <string> [[-Domain] <string>]
    [-NotificationId] <string> [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-GANotification [-Customer] <string> [[-Domain] <string>] [[-All]]
    [[-MaxResults] <int>] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-GANotification allows you to get one or more notifications for the Google Apps customer.

For more information, see the [Directory API Notifications Reference](https://developers.google.com/admin-sdk/directory/v1/reference/notifications).

##Parameters
####[API Parameters]()
#####*Customer*
The unique ID for the customer's Google account.

#####*NotificationID*
The unique ID of the notification.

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
