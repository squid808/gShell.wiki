#Stop-GAChannel

##Summary
Stop watching resources through this channel

##Syntax
```powershell
Stop-GAChannel [[-Domain] <string>] -Id <string> -ResourceId
    <string> [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```

##Detailed Description
Stop-GAChannel allows you to stop watching a resource on this channel that you have previously been watching.

For more information, see the [Directory API Channels Reference](https://developers.google.com/admin-sdk/directory/v1/reference/channels).

##Parameters
####[API Parameters](https://developers.google.com/admin-sdk/directory/v1/reference/channels/stop)
#####*Id*
A UUID or similar unique string that identifies this channel.

#####*ResourseId*
An opaque ID that identifies the resource being watched on this channel. Stable across different API versions.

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
