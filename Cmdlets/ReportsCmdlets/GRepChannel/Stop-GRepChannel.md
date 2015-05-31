#Stop-GRepChannel

##Summary
Stop watching for changes to a resource.

##Syntax
```powershell
Stop-GRepChannel -Id <string> -ResourceId <string> [-Force] [-Domain
    <string>] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Stop watching for changes to a resource. Seriously.

For more information, see the [Reports API Channels Reference](https://developers.google.com/admin-sdk/reports/v1/reference/channels).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/reports/v1/reference/channels/stop)

#####*Id*
A UUID or similar unique string that identifies this channel.

#####*ResourceId*
An opaque ID that identifies the resource being watched on this channel. Stable across different API versions.

####*Other Parameters*
***Standard Parameters*** - Domain

##Examples
This Cmdlet is untested.

#####Output
If successful, this method returns an empty response body.

######Edited: 3/13/2015
