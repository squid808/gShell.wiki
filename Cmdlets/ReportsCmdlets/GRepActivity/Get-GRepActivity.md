#Get-GRepActivity

##Summary
Retrieves a list of activities for a specific customer's account and application such as the Admin console and Google Drive.

##Syntax
```powershell
Get-GRepActivity [-ApplicationName] <ApplicationName> {admin | calendar |
    drive | login | token} [-UserKey] <string> [[-MaxResults] <int>]
    [-CustomerId <string>] [-ActorIpAddress <string>] [-StartDateTime
    <datetime>] [-EndDateTime <datetime>] [-EventName <string>] [-Filters
    <string>] [-Domain <string>] [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-GRepActivity [-ApplicationName] <ApplicationName> {admin | calendar |
    drive | login | token} [-UserKey] <string> [[-MaxResults] <int>]
    [-CustomerId <string>] [-ActorIpAddress <string>] [-StartTime <string>]
    [-EndTime <string>] [-EventName <string>] [-Filters <string>] [-Domain
    <string>] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-GRepActivity allows you to retrieve a list of activities for... you know what, just read the summary.

For more information, see the [Reports API Activities Reference](https://developers.google.com/admin-sdk/reports/v1/reference/activities).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/reports/v1/reference/activities/list)
#####*ApplicationName*
Application name for which the events are to be retrieved. The possible values include: admin, calendar, drive, login, token

#####*UserKey*
The value can be:
all – Returns all administrator information.
userKey – Represents the user's unique Google Apps profile ID or the primary email address of the person or entity making the change to the application, or causes a change to happen.

#####*CustomerId*
The unique ID of the customer to retrieve data for.

#####*ActorIpAddress*
The Internet Protocol (IP) Address of host where the event was performed. This is an additional way to filter a report's summary using the IP address of the user whose activity is being reported. This IP address may or may not reflect the user's physical location.

#####*EndDateTime*
The same as *EndTime*, but in a DateTime format instead of a string (See also: [Get-Date](https://technet.microsoft.com/en-us/library/hh849887.aspx))

#####*EndTime*
Sets the end of the range of time shown in the report. The date is in the RFC 3339 format, for example 2010-10-28T10:26:35.000Z. The default value is the approximate time of the API request.

#####*EventName*
The name of the event being queried by the API. For more information about eventName query strings and parameters see the [API Guide](https://developers.google.com/admin-sdk/reports/v1/reference/activities/list).

#####*Filters*
The filters query string is a comma-separated list. For more information about filter query strings and parameters see the [API Guide](https://developers.google.com/admin-sdk/reports/v1/reference/activities/list).

#####*StartDateTime*
The same as *StartTime*, but in a DateTime format instead of a string (See also: [Get-Date](https://technet.microsoft.com/en-us/library/hh849887.aspx))

#####*StartTime*
Sets the beginning of the range of time shown in the report. The date is in the RFC 3339 format, for example 2010-10-28T10:26:35.000Z. The report returns all activities from startTime until endTime. The startTime must be before the endTime (if specified) and the current time when the request is made, or the API returns an error.

####*Other Parameters*
***Standard Parameters*** - Domain

***Common Get All Parameters*** - MaxResults


##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell
Get-GRepActivity -ApplicationName login -UserKey myuser
```

```powershell
Get-GRepActivity login myuser
```

#####Description
These identical examples will retrieve a list of login information for the user MyUser, who is part of the default domain.

#####Output
```powershell
Actor       : Google.Apis.Admin.Reports.reports_v1.Data.Activity+ActorData
ETag        : "v...8"
Events      : {login_success}
Id          : Google.Apis.Admin.Reports.reports_v1.Data.Activity+IdData
IpAddress   : 1.0.0.1
Kind        : admin#reports#activity
OwnerDomain :
```

####-------------------------- EXAMPLE 2 --------------------------
Command Prompt: *C:\PS>*
```powershell
Get-GRepActivity admin all
```

#####Description
This example retrieves all admin activities.

#####Output
```powershell
Actor       : Google.Apis.Admin.Reports.reports_v1.Data.Activity+ActorData
ETag        : "v...Q"
Events      : {ADD_GROUP_MEMBER}
Id          : Google.Apis.Admin.Reports.reports_v1.Data.Activity+IdData
IpAddress   : 1.0.0.1
Kind        : admin#reports#activity
OwnerDomain :
```

######Edited: 3/13/2015
