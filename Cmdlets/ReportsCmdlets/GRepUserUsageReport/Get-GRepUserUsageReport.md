#Get-GRepUserUsageReport

##Summary
Retrieves a report which is a collection of properties and statistics for a set of account users.

##Syntax
```powershell
Get-GRepUserUsageReport [-Date] <datetime> [-UserKey] <string>
    [[-CustomerId] <string>] [[-Filters] <string>] [[-Parameters] <string>]
    [[-MaxResults] <int>] [-Domain <string>] [-WhatIf] [-Confirm]  
    [<CommonParameters>]

Get-GRepUserUsageReport [-DateString] <string> [-UserKey] <string>
    [[-CustomerId] <string>] [[-Filters] <string>] [[-Parameters] <string>]
    [[-MaxResults] <int>] [-Domain <string>] [-WhatIf] [-Confirm]  
    [<CommonParameters>]
```

##Detailed Description
Get-GRepUserUsageReport returns Google Apps service activities across your account's users.

For more information, see the [Reports API UserUsageReport Reference](https://developers.google.com/admin-sdk/reports/v1/reference/userUsageReport).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/reports/v1/reference/userUsageReport)

#####*Date*
A Datetime version of DateString. (See also: [Get-Date](https://technet.microsoft.com/en-us/library/hh849887.aspx))

#####*DateString*
Represents the date the usage occurred. The timestamp is in the ISO 8601 format, yyyy-mm-dd. We recommend you use your account's time zone for this.

#####*UserKey*
The value can be:
all – Returns all administrator information.
userKey – Represents the user's unique Google Apps profile ID or the primary email address of the person or entity making the change to the application, or causes a change to happen.

#####*CustomerId*
The unique ID of the customer to retrieve data for.

#####*Filters*
The filters query string is a comma-separated list of an application's event parameters where the parameter's value is manipulated by a relational operator. The filters query string includes the name of the application whose usage is returned in the report. The application values for the Users usage report include accounts, docs, and gmail.
Filters are in the form [application name]:[paramter name][relational operator][parameter value],....

#####*Parameters*
The parameters query string is a comma-separated list of event parameters that refine a report's results. The parameter is associated with a specific application. The application values for the Users usage report include accounts, docs, and gmail.

####*Other Parameters*
***Standard Parameters*** - Domain

***Common Get All Parameters*** - MaxResults



##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell
Get-GRepUserUsageReport (Get-Date).AddDays(-2) "MyUserName" | Format-List
```

#####Description
Get the full user usage report for the user MyUserName@domain.com where domain.com is the default domain.

#####Output
```powershell
Kind       : admin#reports#usageReports
properties : {[accounts, System.Collections.Generic.List`1[Google.Apis.Admin.Re
             ports.reports_v1.Data.UsageReport+ParametersData]]}
Warnings   : {}
```
##See Also
[[Get-GRepCustomerUsageReport]]

######Edited: 3/13/2015
