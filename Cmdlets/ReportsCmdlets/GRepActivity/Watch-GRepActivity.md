#Watch-GRepActivity

##Summary
Start receiving notifications for account activities.

##Syntax
```powershell
Watch-GRepActivity [-ApplicationName] <ApplicationName> {admin | calendar
    | drive | login | token} [-UserKey] <string> [-EventName <string>]
    [-Filters <string>] [-Id <string>] [-Token <string>] [-Expiration <long>]
    [-Type <string>] [-Address <string>] [-Payload <bool>] [-Ttl <string>]
    [-Domain <string>] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Watch-GRepActivity allows you to initiate the process to start receiving notifications for account activities. Once you have set something to be watched, you will need a way to [Receive Push Notifications](https://developers.google.com/admin-sdk/reports/v1/guides/push).

For more information, see the [Reports API Activities Reference](https://developers.google.com/admin-sdk/reports/v1/reference/activities).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/reports/v1/reference/activities/watch)
#####*ApplicationName*
Application name for which the events are to be retrieved. The possible values include: admin, calendar, drive, login, token

#####*UserKey*
Represents the profile id or the user email for which the data should be filtered. When 'all' is specified as the userKey, it returns activity events for all users.

#####*EventName*
Name of the event being queried.

#####*Filters*
Event parameters in the form [parameter1 name][operator][parameter1 value],[parameter2 name][operator][parameter2 value],...

#####*Id*
A UUID or similar unique string that identifies this channel.

#####*Token*
An arbitrary string delivered to the target address with each notification delivered over this channel. Optional.

#####*Expiration*
Date and time of notification channel expiration, expressed as a Unix timestamp, in milliseconds. Optional.

#####*Type*
The type of delivery mechanism used for this channel.

#####*Address*
The address where notifications are delivered for this channel.

#####*Payload*
A Boolean value to indicate whether payload is wanted. Optional.

#####*Ttl*
Specifies the time-to-live in seconds for the notification channel. The default is 86,400 seconds. Optional.

####*Other Parameters*
***Standard Parameters*** - Domain

##Examples
This Cmdlet is untested.

######Edited: 3/13/2015
