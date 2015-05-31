#Get-GRepCustomerUsageReport

##Summary
Retrieves a report which is a collection of properties and statistics for a specific customer's account.

##Syntax
```powershell
Get-GRepCustomerUsageReport [-Date] <datetime> [[-CustomerId] <string>]
    [[-Parameters] <string>] [[-MaxResults] <int>] [-Domain <string>]
    [-WhatIf] [-Confirm]  [<CommonParameters>]

Get-GRepCustomerUsageReport [-DateString] <string> [[-CustomerId]
    <string>] [[-Parameters] <string>] [[-MaxResults] <int>] [-Domain
    <string>] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Get-GRepCustomerUsageReport returns Google Apps service activities within and account. These reports can be customized and filtered for specific usage information. The maximum time period for each report is the last 180 days.

For more information, see the [Reports API CustomerUsageReports Reference](https://developers.google.com/admin-sdk/reports/v1/reference/customerUsageReports).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/reports/v1/reference/customerUsageReports/get)

#####*Date*
A Datetime version of DateString. (See also: [Get-Date](https://technet.microsoft.com/en-us/library/hh849887.aspx))

#####*DateString*
Represents the date the usage occurred. The timestamp is in the ISO 8601 format, yyyy-mm-dd. We recommend you use your account's time zone for this.

#####*CustomerId*
The unique ID of the customer to retrieve data for.

#####*Parameters*
The parameters query string is a comma-separated list of event parameters that refine a report's results. The parameter is associated with a specific application. The application values for the Customers usage report include accounts, calendar, cros, docs, gmail, gplus, device_management, and sites.
A parameters query string is in the CSV form of app_name1:param_name1, app_name2:param_name2.

####*Other Parameters*
***Standard Parameters*** - Domain

***Common Get All Parameters*** - MaxResults


##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell
Get-GRepCustomerUsageReport -Date (Get-Date).AddDays(-15) | Format-List
```

#####Description
Get the customer usage report for 15 days ago. Drill down in to the object's properties individually to access more (see example 2)

#####Output
```powershell
Kind       : admin#reports#usageReports
properties : {[sites, System.Collections.Generic.List`1[Google.Apis.Admin.Repor
             ts.reports_v1.Data.UsageReport+ParametersData]], [accounts, System
             .Collections.Generic.List`1[Google.Apis.Admin.Reports.reports_v1.D
             ata.UsageReport+ParametersData]], [calendar, System.Collections.Ge
             neric.List`1[Google.Apis.Admin.Reports.reports_v1.Data.UsageReport
             +ParametersData]], [gplus, System.Collections.Generic.List`1[Googl
             e.Apis.Admin.Reports.reports_v1.Data.UsageReport+ParametersData]].
             ..}
Warnings   : {}
```

####-------------------------- EXAMPLE 2 --------------------------
Command Prompt: *C:\PS>*
```powershell
$CUReport = Get-GRepCustomerUsageReport -Date (Get-Date).AddDays(-15)
$CUReport.properties.gmail | select Name, IntValue -first 1
```

#####Description
Get the customer usage report for 15 days ago, choosing the gmail properties and showing only the first result's name and int value.

#####Output
```powershell
Name                                                                   IntValue
----                                                                   --------
gmail:num_1day_active_users                                                   0
```

####-------------------------- EXAMPLE 3 --------------------------
Command Prompt: *C:\PS>*
```powershell
(Get-GRepCustomerUsageReport -Date (Get-Date).AddDays(-2) -Parameters "accounts:apps_total_licenses, accounts:apps_used_licenses").properties.accounts | select name, intvalue
```

#####Description
Display the available apps total license and apps used license information for the default domain for two days ago (often the most recent report). We first execute the Get-Date cmdlet in the parenthesis to return the DateTime representation of today, then take two days away. We then execute the Get-GRepCustomerUsageReport with that date, defining only the two parameters we want to see (to make it slightly faster and to reduce clutter), and then we show only the properties of those results we want to see.

Note: If we wanted to not use the -Parameters option and instead just filter out the results we wanted, we could use something like this in front of the select statement in the pipeline:
where {$_.Name -like "*license*"}

#####Output
```powershell
Name                                                                   IntValue
----                                                                   --------
accounts:apps_total_licenses                                                  0
accounts:apps_used_licenses                                                   0
```

##See Also
[[Get-GRepUserUsageReport]]

######Edited: 3/13/2015
